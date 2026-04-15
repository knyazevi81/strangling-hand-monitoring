# strangling-hand-monitoring

Мониторинг для Savebit — Prometheus + Grafana.

## Структура

```
compose/docker-compose.yml          — запуск prometheus + grafana
prometheus/prometheus.yml           — scrape бэкенда каждые 15 сек
grafana/provisioning/               — автонастройка datasource и дашборда
grafana/dashboards/savebit.json     — готовый дашборд (24 панели)
grafana.conf                        — nginx конфиг (кладётся во фронт-репозиторий)
```

## Деплой

### 1. Склонируй репозиторий на сервер

```bash
git clone ... /home/strangling-hand-monitoring
cd /home/strangling-hand-monitoring
```

### 2. Создай .env

```bash
cp .env.example .env
nano .env  # вставь надёжный пароль
```

### 3. Скопируй nginx конфиг во фронт

```bash
cp grafana.conf /home/strangling-hand-frontend/nginx/conf.d/grafana.conf
docker exec nginx nginx -s reload
```

### 4. Запусти

```bash
docker compose -f compose/docker-compose.yml --env-file .env up -d
```

### 5. Проверь

```bash
# Grafana живая
curl http://localhost:3001/api/health

# Prometheus scraping бэкенд
curl http://localhost:9090/api/v1/targets | python3 -m json.tool | grep health
```

Открывай **https://grafana.savebit.ru** → логин `admin` / пароль из `.env`.

## Как это работает

```
Бэкенд :8000/metrics
        ↑ scrape каждые 15 сек
Prometheus :9090
        ↑ datasource
Grafana :3001
        ↑ proxy
nginx (фронт-репозиторий)
        ↑ SSL
grafana.savebit.ru
```

## Данные

Метрики хранятся **30 дней** в Docker volume `prometheus_data`.  
`docker compose down` — данные остаются.  
`docker compose down -v` — данные удаляются.
