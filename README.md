# Домашнее задание к занятию 14 «Средство визуализации Grafana»

**Выполнил:** Дудников Даниил

---

## Задание 1. Подключение Datasource

Развернул Prometheus + Grafana + Node Exporter через `docker-compose`.

В Grafana подключил Prometheus как источник данных:

![Datasource](screenshots/01-datasource.png)
---

## Задание 2. Dashboard с метриками

Создал Dashboard с 4 панелями:

### 1. Утилизация CPU (%)

```bash
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### 2. Load Average (1/5/15)

```bash
node_load1
node_load5
node_load15
```

### 3. Свободная RAM (MB)

```bash
node_memory_MemFree_bytes / 1024 / 1024
```

### 4. Свободное место на диске (GB)

```bash
node_filesystem_avail_bytes{mountpoint="/"} / 1024 / 1024 / 1024
```

![Dashboard](screenshots/02-dashboard.png)

---

## Задание 3. Настройка Alert

Настроил Alert правило для CPU:

- **Название:** CPU High Usage Alert
- **Условие:** `WHEN avg() OF query(A) IS ABOVE 80`
- **Статус:** Normal (при CPU < 80%) / Firing (при CPU > 80%)

![Alert](screenshots/03-alert-rule.png)

---

## Задание 4. Сохранение Dashboard

Dashboard сохранён в формате JSON в файл `dashboard.json`.

dashboard.json — полная JSON-модель Dashboard, экспортированная из Grafana.

Файл находится в корне репозитория и содержит все настройки панелей, запросы, датасорсы и визуализацию.

</details>

Полный JSON доступен в файле `dashboard.json` в репозитории.
