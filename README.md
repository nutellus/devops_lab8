# Лабораторная работа 8. Docker Compose

Ubuntu 1, пользователь andre.

## 1. Запуск Flask и Redis

```
cd ~/lab8/flask_redis
sudo docker compose up -d
sudo docker compose ps
```

## 2. Запуск мониторинга

```
cd ~/lab8/monitoring
sudo docker compose up -d
sudo docker compose ps
```

## 3. Проверка счетчика

```
curl localhost:8000
curl localhost:8000
```

Flask увеличивает счетчик в Redis при каждом запросе. Blackbox тоже заходит на сайт каждые 5 секунд.

## 4. Firefox в Ubuntu

Сайт. Обновить страницу и показать счетчик.

```
http://localhost:8000
```

Prometheus. В группе blackbox-http три цели. UP означает, что Prometheus получил метрики от Blackbox.

```
http://localhost:9090/targets
```

Grafana. Открыть Dashboards → Blackbox Exporter (HTTP prober) → Last 15 minutes.

```
http://localhost:3000
```

В таблице показать статус сайтов и код ответа. На графике ниже показано время проверки.

## 5. Если попросят показать файлы

Приложение и контейнеры Flask и Redis.

```
cd ~/lab8/flask_redis
cat app.py
cat Dockerfile
cat compose.yaml
```

Мониторинг и список проверяемых сайтов.

```
cd ~/lab8/monitoring
cat compose.yaml
cat prometheus/prometheus.yml
cat grafana/datasource.yml
```
