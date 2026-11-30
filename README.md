https://github.com/oleglaptev/Observability1
# Лабораторная работа №1 — Метрики и Prometheus

Курс «Наблюдаемость распределённых систем»

Учебный стенд наблюдаемости: небольшое приложение обработки заказов (API + Worker),
для которого самостоятельно настроен сбор метрик приложения, PostgreSQL, RabbitMQ,
хоста и контейнеров, а также доставка метрик в долгосрочное хранилище VictoriaMetrics.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green)
![Prometheus](https://img.shields.io/badge/Prometheus-2.53-orange)
![VictoriaMetrics](https://img.shields.io/badge/VictoriaMetrics-1.101-blueviolet)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED)

---

## Цель работы

Написать приложение-стенд и настроить полный контур наблюдаемости:
встроенные метрики кода, готовые инфраструктурные экспортеры,
собственный exporter-адаптер (JSON → Prometheus), сбор метрик Prometheus
и долгосрочное хранение в VictoriaMetrics через `remote_write`.

---

## Архитектура стенда
<img width="903" height="939" alt="image" src="https://github.com/user-attachments/assets/7625609f-8016-4d79-bf86-729defe6830d" />


**Жизненный цикл заказа:** `POST /orders` → запись `NEW` в PostgreSQL →
сообщение в RabbitMQ → Worker переводит в `PROCESSING` → ждёт
`PROCESSING_DELAY_MS` → переводит в `DONE` и проставляет `processed_at`.

---

## Технологический стек

| Слой | Технология |
|---|---|
| Язык / фреймворк | Python 3.11, FastAPI, uvicorn |
| База данных | PostgreSQL 16 |
| Брокер сообщений | RabbitMQ 3.13 (management + prometheus plugin) |
| Метрики кода | prometheus-client |
| Сбор метрик | Prometheus 2.53 |
| Долгосрочное хранение | VictoriaMetrics 1.101 |
| Инфраструктурные экспортеры | node_exporter, cAdvisor, postgres_exporter, rabbitmq_prometheus |
| Упаковка | Docker, docker-compose |

---

## Быстрый старт

Требуется: Docker + Docker Compose.

```bash
git clone [https://github.com/oleglaptev/Observability1/]
cd Observability1
docker-compose up -d --build
```

Проверка:

```bash
curl http://localhost:8080/health          # {"status":"ok"}
curl http://localhost:9090/targets         # все цели UP (или открыть в браузере)
```

Генерация нагрузки (PowerShell):

```powershell
for ($i = 1; $i -le 50; $i++) {
    Invoke-RestMethod -Method POST -Uri "http://localhost:8080/orders" `
      -ContentType "application/json" `
      -Body (@{ amount = (Get-Random -Minimum 100 -Maximum 5000); items_count = (Get-Random -Minimum 1 -Maximum 10) } | ConvertTo-Json)
}
```

### Компоненты и адреса

| Компонент | Адрес | Назначение |
|---|---|---|
| API | http://localhost:8080 | бизнес-ручки + `/metrics`, `/internal/stats`, Swagger: `/docs` |
| Worker metrics | http://localhost:9101/metrics | метрика времени обработки |
| Собственный exporter | http://localhost:9102/metrics | Gauge-метрики из `/internal/stats` |
| RabbitMQ Management | http://localhost:15672 | guest / guest |
| RabbitMQ metrics | http://localhost:15692/metrics | встроенный prometheus-плагин |
| node_exporter | http://localhost:9100/metrics | метрики хоста |
| cAdvisor | http://localhost:8081 | метрики контейнеров |
| postgres_exporter | http://localhost:9187/metrics | метрики PostgreSQL |
| Prometheus | http://localhost:9090 | сбор метрик, Targets, Graph |
| VictoriaMetrics | http://localhost:8428 / `/vmui` | долгосрочное хранение |

---

## 📈 Метрики

### Метрики API (встроенные, prometheus-client в коде)

| Метрика | Тип | Метки | Когда обновляется |
|---|---|---|---|
| `http_requests_total` | Counter | `method`, `route`, `status` | после каждого HTTP-запроса |
| `http_request_duration_seconds` | Histogram | `method`, `route` | после каждого HTTP-запроса |
| `shop_orders_created_total` | Counter | — | после успешного `POST /orders` |

### Метрика Worker (встроенная)

| Метрика | Тип | Когда обновляется |
|---|---|---|
| `shop_order_processing_duration_seconds` | Histogram | по завершении обработки заказа (сообщение из RabbitMQ → статус `DONE`) |

### Метрики собственного exporter (адаптер JSON → Prometheus)

| Метрика | Тип | Источник |
|---|---|---|
| `shop_stats_orders_new` | Gauge | `orders_new` из `/internal/stats` |
| `shop_stats_orders_processing` | Gauge | `orders_processing` |
| `shop_stats_orders_done` | Gauge | `orders_done` |
| `shop_stats_seconds_since_last_processed` | Gauge | `now() − last_processed_at` |

> Дублирования нет: текущие состояния `NEW / PROCESSING / DONE` не выводятся
> через `/metrics` API — их создаёт только собственный exporter,
> а HTTP-метрики и время обработки живут только в коде API/Worker.

### Готовые метрики инфраструктуры

| Источник | Метрики |
|---|---|
| node_exporter | `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, `node_filesystem_avail_bytes` |
| cAdvisor | `container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`, `container_network_receive_bytes_total` / `..._transmit_bytes_total` |
| postgres_exporter | `pg_up`, `pg_stat_database_numbackends`, `pg_stat_database_xact_commit_total` |
| rabbitmq_prometheus | `rabbitmq_queue_messages_ready`, `rabbitmq_queue_messages_unacked`, `rabbitmq_queue_consumers`, `rabbitmq_connections` |

---

## ⚙️ Конфигурация мониторинга

`prometheus/prometheus.yml`: 7 целей scrape
(`api`, `worker`, `custom_exporter`, `node_exporter`, `cadvisor`,
`postgres_exporter`, `rabbitmq`) + `remote_write` в VictoriaMetrics:

```yaml
remote_write:
  - url: 'http://victoria_metrics:8428/api/v1/write'
```

Проверка доставки данных в VictoriaMetrics:

```bash
curl "http://localhost:8428/api/v1/query?query=up"
```
<img width="2074" height="782" alt="image" src="https://github.com/user-attachments/assets/c0fd5a33-ec90-4ffb-9b81-0b538adbd6de" />

### Скриншот Prometheus → Targets (все цели UP)

<img width="1722" height="1151" alt="Снимок экрана 2026-11-03 152045" src="https://github.com/user-attachments/assets/e308163c-83e6-47cf-adcf-10aa145e61c0" />

---

## PromQL-запросы
### 1 | Сколько запросов в секунду получает API? | `sum(rate(http_requests_total[1m]))`
<img width="2215" height="955" alt="Снимок экрана 2026-11-03 020556" src="https://github.com/user-attachments/assets/92199a61-640e-4de5-b9f2-52f6cc7e95e9" />
Показывает суммарный RPS по всем ручкам API; «полка» ~0.12 req/s в покое — это служебный трафик (scrape Prometheus и опрос exporter), пики — пользовательская нагрузка.

### 2 | Какой p95 времени ответа POST /orders? | `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{method="POST",route="/orders"}[5m])) by (le))` 
<img width="2196" height="946" alt="Снимок экрана 2026-11-03 020612" src="https://github.com/user-attachments/assets/41b1c172-e573-4710-abc0-3123b3d81d2a" />
Показывает 95-й перцентиль из гистограммы длительностей.

### 3 | Сколько памяти использует контейнер API? | `container_memory_working_set_bytes{name=~".*api.*"} / 1024 / 1024` 
<img width="2216" height="961" alt="Снимок экрана 2026-11-03 020629" src="https://github.com/user-attachments/assets/646d06d2-3a55-47f9-9be0-32a4c5b0da79" />
Рабочая память контейнера API по данным cAdvisor, в МБ.

### 4 | Сколько сообщений сейчас ждут обработки в RabbitMQ? | `rabbitmq_queue_messages_ready` 
<img width="2214" height="941" alt="Снимок экрана 2026-11-03 020639" src="https://github.com/user-attachments/assets/08e78397-b5d0-4d4d-848c-e5f8398418ca" />
Глубина очереди: растёт пиками, когда сообщения приходят быстрее, чем Worker успевает обрабатывать (`PROCESSING_DELAY_MS`), и падает до 0 после выгребания.

### 5 | Сколько заказов сейчас находятся в PROCESSING? | `shop_stats_orders_processing` |
<img width="2207" height="989" alt="Снимок экрана 2026-11-03 020651" src="https://github.com/user-attachments/assets/2462867d-2b6a-45f8-841b-c257d01e38a4" />
Бизнес-показатели, созданные exporter-адаптером из JSON `/internal/stats`.

### 6 | Сколько секунд прошло с момента последнего обработанного заказа? | `shop_stats_seconds_since_last_processed`
<img width="2198" height="973" alt="Снимок экрана 2026-11-03 020702" src="https://github.com/user-attachments/assets/598f7219-ae1a-464a-aabc-bd1444c7d603" />
Бизнес-показатели, созданные exporter-адаптером из JSON `/internal/stats`.

### 7 | Сколько соединений открыто к PostgreSQL? | `pg_stat_database_numbackends{datname="shopdb"}`
<img width="2191" height="1000" alt="Снимок экрана 2026-11-03 020719" src="https://github.com/user-attachments/assets/29af1b1c-647e-4d73-83e2-20f25ab41304" />
Число активных backend-соединений к базе `shopdb`.

---

## Вывод

В работе использованы три способа получения метрик, и они принципиально различаются:

1. **Встроенные метрики API/Worker** рождаются внутри кода в момент выполнения
   операции (HTTP-запрос, обработка заказа). Они описывают поведение сервиса
   изнутри и доступны только потому, что мы владеем исходным кодом.
2. **Готовые метрики инфраструктуры** (node_exporter, cAdvisor,
   postgres_exporter, rabbitmq_prometheus) собираются внешними агентами без
   изменения кода наблюдаемых систем и описывают состояние хоста, контейнеров
   и зависимостей, а не бизнес-логику.
3. **Метрики собственного exporter** появляются там, где система не умеет
   отдавать формат Prometheus, но предоставляет данные через JSON:
   exporter выступает адаптером-переводчиком, опрашивая `/internal/stats`
   и создавая Gauge-метрики на лету. Это типовой подход для интеграции
   «чужих» или legacy-систем в контур мониторинга.

Prometheus при этом не создаёт исходные метрики сам — он лишь забирает
уже подготовленные значения с ручек `/metrics`, а VictoriaMetrics
обеспечивает их долгосрочное хранение через `remote_write`.

---
# Лабораторная работа №2: Логи и централизованное логирование

## 1. Схема стенда
<img width="1550" height="1390" alt="Наблюдаемость2" src="https://github.com/user-attachments/assets/14b692d2-48b7-4e30-bcfe-f1a1d0db9adb" />

## 2. Реализация request_id
- **Генерация:** Middleware в API генерирует UUID или берет из заголовка `X-Request-ID`.
- **Передача:** В RabbitMQ отправляется JSON `{"order_id": ..., "request_id": ...}`.
- **Приём:** Worker парсит JSON и использует `request_id` во всех логах.

## 3. Примеры логов (JSON)
**API (order_created):**
```json
{"timestamp": "2026-11-18T16:39:14.933Z", "level": "INFO", "service": "api", "event": "order_created", "request_id": "lab2-slow-12", "order_id": 433, "amount": 250.0, "items_count": 2}
```
**Worker (processing_finished):**
```json
{"timestamp": "2026-11-18T16:40:13.508Z", "level": "INFO", "service": "worker", "event": "processing_finished", "request_id": "lab2-slow-12", "order_id": 433, "duration_ms": 5006.12}
```
## 4. Сценарий медленного Worker
- **Условие:** `PROCESSING_DELAY_MS=5000`, серия из 12 заказов.
- **Метрики (Prometheus):**
  - `rabbitmq_queue_messages_ready`: пик до 11 сообщений.
  - `histogram_quantile(0.95, ...)`: рост p95 времени обработки до 5с.
- **Анализ заказа lab2-slow-12 (Kibana):**
  - Время в очереди: 53 561 мс.
  - Время обработки: 5 006 мс.
  - **Вывод:** Основная задержка (91% времени) возникла в очереди RabbitMQ из-за ограниченной пропускной способности одного Worker'а.

## 5. Скриншоты
5.1. Data View в Kibana.
<img width="1831" height="1028" alt="Снимок экрана 2026-11-18 162627" src="https://github.com/user-attachments/assets/abac608f-3941-4bf9-be22-b27af7ec2c0f" />

5.2. Поиск по `order_id`.
<img width="1924" height="918" alt="Снимок экрана 2026-11-18 164156" src="https://github.com/user-attachments/assets/4c4c9ebe-cf1c-44f2-9165-1820cb21ca77" />

5.3. Поиск по `request_id`.
<img width="1767" height="1037" alt="Снимок экрана 2026-11-18 164235" src="https://github.com/user-attachments/assets/de6bc049-9f27-4c75-b036-94e432639019" />

5.4. Рост времени обработки заказа. После увеличения задержки Worker'а до 5 секунд метрика p95 выросла пропорционально, подтверждая, что обработка замедлилась.
<img width="2200" height="938" alt="Снимок экрана 2026-11-18 164056" src="https://github.com/user-attachments/assets/228be05d-1792-4126-9582-4c0d0e75d896" />

5.5. Динамика очереди необработанных заказов. Пик в 9 заказов возник из-за того, что пропускная способность одного Worker'а (1 заказ / 5 сек) оказалась ниже скорости поступления запросов. Метрика наглядно показывает момент перегрузки системы.
<img width="2178" height="915" alt="Снимок экрана 2026-11-18 164041" src="https://github.com/user-attachments/assets/cfed396c-be8a-49b8-8874-d64177d6d376" />


## 6. Вывод
- **Метрики** (Prometheus) отвечают на вопрос «Что происходит с системой в целом?».
Пример: График rabbitmq_queue_messages_ready вырос — мы видим, что система перегружена, но не знаем, какой именно заказ страдает и почему.
Плюсы: Дешёвое хранение, агрегация, алертинг.
  
- **Логи** (ELK) отвечают на вопрос «Что случилось с конкретным запросом?».
Пример: По request_id: lab2-slow-12 мы восстановили таймлайн и увидели, что 53 секунды заказ лежал в очереди.
Плюсы: Детальный контекст, трассировка ошибок.
**Связка:** Метрики дают сигнал тревоги («очередь растёт»), а логи используются для root-cause анализа конкретного инцидента. Без request_id связать их невозможно.




## Лабораторная работа №3 — Grafana, SLI/SLO и Alertmanager

**Цель:** собрать понятную панель состояния сервиса, определить два показателя
качества (SLI) с заранее выбранными целями (SLO) и настроить автоматические
оповещения Prometheus → Alertmanager → Telegram.
Приложение не менялось: используются метрики из лабораторной 1, логи из лабораторной 2
и переменная `PROCESSING_DELAY_MS` для сценариев деградации.

### 1. Схема стенда

Добавлены два контейнера (Grafana, Alertmanager), файл правил у Prometheus
и внешний сервис Telegram. Принципиально новое: система теперь **сама зовёт
человека** (push-оповещение), а не только отвечает на его запросы к дашбордам.

<img width="1679" height="2290" alt="Наблюдаемость 3-Страница-1 drawio" src="https://github.com/user-attachments/assets/18f95020-48f8-4a18-96cc-94f41bfe3061" />

Новые компоненты:

| Компонент                                      | Адрес / файл                                      | Назначение                                      |
|------------------------------------------------|---------------------------------------------------|-------------------------------------------------|
| Grafana 11.6.0                                 | http://localhost:3000 (admin/admin)               | панель состояния сервиса                        |
| Alertmanager v0.28.1                           | http://localhost:9093                             | приём алертов, группировка, доставка в Telegram |
| `prometheus/rules.yml`                         | монтируется в `/etc/prometheus/rules.yml`         | 3 правила оповещений                            |
| `alertmanager/alertmanager.example.yml`        | рабочая копия `alertmanager.yml` — в `.gitignore` | конфиг receiver без токена (сдаётся)            |
| `grafana/provisioning/`, `grafana/dashboards/` | —                                                 | datasource и дашборд как код                    |

### 2. Новые возможности стенда

#### 2.1 Grafana: панель и provisioning как код

**Как работает.** При старте контейнера Grafana читает файлы из
`/etc/grafana/provisioning`: `datasources/prometheus.yml` подключает Prometheus
(`http://prometheus:9090`, uid `prometheus`), а `dashboards/lab3.yml` загружает
дашборд из `grafana/dashboards/lab3.json`. Стенд воспроизводится с нуля одной командой `docker compose up -d`.

**Панель** (uid `lab3-shop`): сверху два SLI с подсветкой фона по SLO,
ниже — метрики для поиска причины деградации.

| Панель           | Что показывает                        | Запрос                                                                                                                  |
|------------------|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| SLI 1            | успешность POST /orders, %            | формула из п. 2.2                                                                                                       |
| SLI 2            | p95 обработки заказа, с               | формула из п. 2.2                                                                                                       |
| Запросы к API    | RPS                                   | `sum(rate(http_requests_total[1m]))`                                                                                    |
| Время ответа API | p95 POST /orders                      | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{method="POST",route="/orders"}[5m])))` |
| Очередь RabbitMQ | ready / unacked                       | `rabbitmq_queue_messages_ready`, `rabbitmq_queue_messages_unacked`                                                      |
| Worker           | p95 обработки + красная линия SLO 5 с | формула SLI 2                                                                                                           |
| PostgreSQL       | подключения к shopdb                  | `pg_stat_database_numbackends{datname="shopdb"}`                                                                        |

**Использование.** Открыть :3000 → Dashboards → «Lab 3 — Shop». Правки в UI
разрешены (`allowUiUpdates: true`), но источник правды — JSON в репозитории:
изменил панель - Share - Export - сохранил в `grafana/dashboards/lab3.json`.

#### 2.2 SLI и SLO

SLI — измеренное значение. SLO — цель, которую команда выбирает **заранее**
(не «вычисляется» из метрик).

| SLI                             | Формула                                 | PromQL                                                                                                                                                      |  SLO  |
|---------------------------------|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|
| №1: успешность POST /orders     | успешные (2xx) / все × 100%, окно 5 мин | `100 * sum(rate(http_requests_total{method="POST",route="/orders",status=~"2.."}[5m])) / sum(rate(http_requests_total{method="POST",route="/orders"}[5m]))` | ≥ 99% |
| №2: p95 обработки заказа Worker | 95-й перцентиль гистограммы, окно 5 мин | `histogram_quantile(0.95, sum by (le) (rate(shop_order_processing_duration_seconds_bucket[5m])))`                                                           | ≤ 5 с |

Пример: 99 успешных из 100 запросов → SLI = 99%, цель выполнена.
p95 = 1.8 с ≤ 5 с — выполнена; p95 = 7.2 с — не выполнена.

Честные примечания по стенду:
- гистограмма Worker использует дефолтные бакеты prometheus_client,
  `histogram_quantile` интерполирует внутри бакета: p95 ≈ 2.4 с при фактической
  задержке 1 с и ≈ 7.4 с при 5 с. На сравнение с SLO 5 с это не влияет;
- без трафика в окне оба SLI = NaN → панель показывает «No data» (норма);
  для скриншотов и экспериментов использовался фоновый генератор заказов.

#### 2.3 Правила оповещений в Prometheus

**Как работает.** Prometheus каждые 15 с (`evaluation_interval`) вычисляет
`expr` каждого правила из `rules.yml`. Если условие истинно, алерт переходит
в `pending` и должен продержаться истинным весь период `for` — только тогда
он становится `firing` и отправляется в Alertmanager. Если условие сорвалось
раньше `for` — алерт молча возвращается в `inactive` (защита от шума).

<img width="586" height="436" alt="Наблюдаемость 3-Страница-2 drawio (2)" src="https://github.com/user-attachments/assets/4610b5ac-4092-4ea4-8840-54616a5bcce7" />


| Алерт           | Условие                              | for   | severity  |
|-----------------|--------------------------------------|-------|-----------|
| WorkerSlow      | p95 обработки заказа > 5 с           | 2m    | warning   |
| RabbitQueueHigh | `rabbitmq_queue_messages_ready > 20` | 2m    | warning   |
| ApiDown         | `up{job="api"} == 0`                 | 1m    | critical  |

Пример правила (полный файл — `prometheus/rules.yml`); `summary` и `description`
делают сообщение понятным без открытия графиков:

```yaml
- alert: WorkerSlow
  expr: histogram_quantile(0.95, sum by (le) (rate(shop_order_processing_duration_seconds_bucket[5m]))) > 5
  for: 2m
  labels:
    severity: warning
    service: worker
  annotations:
    summary: "Worker медленно обрабатывает заказы"
    description: >-
      p95 времени обработки заказа = {{ $value | printf "%.2f" }} с
      (SLO: не больше 5 с). Держится дольше 2 минут.
```

Подключение к Prometheus (`prometheus.yml`):

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]
rule_files:
  - /etc/prometheus/rules.yml
```

**Использование:** :9090/rules (правила и health), :9090/alerts
(inactive/pending/firing и время перехода).

#### 2.4 Alertmanager → Telegram

**Как работает.** Prometheus доставляет активные алерты на
`POST /api/v2/alerts`. Alertmanager группирует их (`group_by: [alertname]`),
ждёт `group_wait` (10 с — чтобы собрать «пачку» simultaneous-алертов),
отправляет сообщение боту через Bot API и после восстановления шлёт RESOLVED
(`send_resolved: true`). Полный путь на примере WorkerSlow:

<img width="1148" height="890" alt="Наблюдаемость 3-Страница-3 drawio (1)" src="https://github.com/user-attachments/assets/cb29a584-2b3c-4aa8-b3b7-749bf249de3a" />

Конфигурация (`alertmanager/alertmanager.example.yml`, токен скрыт):

```yaml
route:
  receiver: telegram
  group_by: ["alertname"]
  group_wait: 10s
  group_interval: 30s
  repeat_interval: 1h

receivers:
  - name: telegram
    telegram_configs:
      - bot_token: "<BOT_TOKEN>"
        chat_id: 123456789
        send_resolved: true
        parse_mode: HTML
```

| Параметр        | Значение | Смысл                                                              |
|-----------------|----------|--------------------------------------------------------------------|
| group_wait      | 10s      | пауза перед первой отправкой группы                                |
| group_interval  | 30s      | минимальный интервал между сообщениями по группе (в т.ч. RESOLVED) |
| repeat_interval | 1h       | повтор, если алерт всё ещё firing                                  |
| send_resolved   | true     | присылать сообщение о восстановлении                               |

**Получение токена и chat_id:** бот создаётся через @BotFather (`/newbot`);
обязательно нажать Start в чате с ботом (бот не пишет первым); затем:

```powershell
$token = "PASTE_BOT_TOKEN"
Invoke-RestMethod "https://api.telegram.org/bot$token/getMe"
(Invoke-RestMethod "https://api.telegram.org/bot$token/getUpdates").result |
  ForEach-Object { $_.message.chat } | Select-Object id, type, username
```

`chat.id` — это `chat_id` (личный чат положительный, группа — отрицательный).
Настоящий токен хранится только в `alertmanager/alertmanager.yml` (`.gitignore`),
в репозитории — example-файл.

### 3. Где что смотреть

| Вопрос                                | Куда идти                                                 |
|---------------------------------------|-----------------------------------------------------------|
| Что сейчас с качеством сервиса?       | Grafana :3000, дашборд `lab3-shop`                        |
| Какие правила есть, healthy ли они?   | Prometheus :9090/rules                                    |
| Есть ли активные алерты?              | Prometheus :9090/alerts или Alertmanager :9093            |
| Дошла ли доставка?                    | Alertmanager UI + логи `docker compose logs alertmanager` |
| Почему деградировал конкретный заказ? | Kibana :5601, поиск по `request_id` (лаба 2)              |

Проверки после запуска (PowerShell):

```powershell
docker compose exec prometheus promtool check rules /etc/prometheus/rules.yml
docker compose exec alertmanager amtool check-config /etc/alertmanager/alertmanager.yml
(Invoke-RestMethod http://localhost:9090/api/v1/rules).data.groups.rules |
  ForEach-Object { [pscustomobject]@{ alert=$_.name; state=$_.state; health=$_.health } } | Format-Table
(Invoke-RestMethod http://localhost:9090/api/v1/alertmanagers).data.activeAlertmanagers
```

Быстрая проверка канала без деградации — тестовый алерт прямо в Alertmanager:

```powershell
$alert = @(@{ labels = @{ alertname = "TestAlert"; severity = "warning" }
              annotations = @{ summary = "Тест канала"; description = "Проверка Alertmanager - Telegram" } })
$body = ConvertTo-Json -InputObject $alert -Depth 5
if ($body -notmatch '^\s*\[') { $body = "[$body]" }
Invoke-RestMethod http://localhost:9093/api/v2/alerts -Method Post -ContentType 'application/json' -Body $body
```

### 4. Эксперименты FIRING → RESOLVED

Фоновая нагрузка (отдельное окно PowerShell):

```powershell
while ($true) {
  try { Invoke-RestMethod -Uri http://localhost:8080/orders -Method Post `
        -ContentType 'application/json' -Body '{"amount": 100, "items_count": 1}' | Out-Null }
  catch { Write-Host "ERR: $($_.Exception.Message)" }
  Start-Sleep -Seconds 2
}
```

| Сценарий        | Деградация                                                                                                                                                    | Восстановление                                            |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| WorkerSlow      | `PROCESSING_DELAY_MS=5000`, `docker compose up -d worker`, нагрузка 1 заказ / 6 с (темп ниже пропускной способности Worker, чтобы не вызвать RabbitQueueHigh) | вернуть `1000`, `up -d worker`, нагрузку не останавливать |
| RabbitQueueHigh | `docker compose stop worker` + burst из 30 заказов                                                                                                            | `docker compose start worker`                             |
| ApiDown         | `docker compose stop api`                                                                                                                                     | `docker compose start api`                                |

Фактические показатели (evaluation_interval 15 с, group_wait 10 с):

| Алерт           | FIRING ожидалось  | FIRING факт | RESOLVED ожидалось     | RESOLVED факт |
|-----------------|-------------------|-------------|------------------------|---------------|
| WorkerSlow      | ~2–3 мин          | 3 мин       | ~5 мин (окно rate[5m]) | 6 мин         |
| RabbitQueueHigh | ~2 мин 15 с       | 2 мин       | ~30–60 с               | 2 мин         |
| ApiDown         | ~1 мин 15 с       | 1 мин       | ~15–45 с               | 1 мин         |

Наблюдение: RESOLVED для WorkerSlow приходит не сразу после фикса —
медленные наблюдения выходят из скользящего окна `rate[5m]` постепенно.
Это свойство окна, а не ошибка конфигурации.

### 5. Скриншоты

5.1. Панель Grafana, baseline: оба SLI зелёные под нагрузкой 1 заказ / 2 с.
<img width="2211" height="1190" alt="image" src="https://github.com/user-attachments/assets/343c1174-6ebe-4d40-a3dd-1382c3cf30ae" />


5.2. Панель во время WorkerSlow: SLI 2 красный, p95 выше линии SLO 5 с.
<img width="1877" height="977" alt="image" src="https://github.com/user-attachments/assets/197b7bae-2f84-4561-a335-4454022c5e22" />


5.3. Prometheus → Alerts: правило в состоянии firing (рядом pending для контраста).
<img width="2237" height="366" alt="image" src="https://github.com/user-attachments/assets/2ad5860a-c12a-4458-a063-ccaec190d554" />


5.4. Alertmanager UI с активным алертом.
<img width="1523" height="562" alt="image" src="https://github.com/user-attachments/assets/0f7140f4-9e32-49f3-9a0a-89dda0268f54" />

5.5. Telegram: сообщения FIRING и RESOLVED.
<img width="908" height="1255" alt="image" src="https://github.com/user-attachments/assets/bf4e4096-165b-440a-b33b-de67a2a1f487" />


### 6. Вывод

- SLI/SLO превращают «кажется, всё работает» в измеримое утверждение:
  доля успешных запросов и p95 сравниваются с заранее выбранными целями.
- Grafana отвечает на вопрос «что сейчас с сервисом» на одном экране:
  сверху качество (SLI), ниже — причины (очередь, p95 Worker, подключения к БД).
- Prometheus rules обнаруживают деградацию автоматически; `for` защищает
  от дребезга, Alertmanager группирует алерты и доставляет FIRING/RESOLVED
  дежурному — смотреть на графики круглосуточно не нужно.
- Связка трёх лабораторных: алерт по метрикам (лабы 1/3) → панель для
  локализации → Kibana по `request_id` (лаба 2) для разбора конкретного заказа.
- Ограничения: p95 по дефолтным бакетам завышен интерполяцией (для точности
  нужны кастомные buckets); окна rate добавляют задержку и срабатыванию,
  и восстановлению алерта.

## 📝 Лицензия

Учебный проект. Свободное использование в образовательных целях.




