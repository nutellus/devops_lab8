# Лабораторная работа 8

Docker Compose. Веб-приложение на Flask и Redis, мониторинг через Prometheus, Blackbox Exporter и Grafana.

## Запуск после включения ВМ

На первой виртуалке под пользователем andre запускаю оба проекта.

```bash
cd ~/lab8/flask_redis
sudo docker compose up -d
sudo docker compose ps

cd ~/lab8/monitoring
sudo docker compose up -d
sudo docker compose ps
```

Проверяю счетчик двумя запросами.

```bash
curl http://localhost:8000
curl http://localhost:8000
```

Открываю в Firefox внутри Ubuntu.

1. [Сайт](http://localhost:8000) — при обновлении страницы счетчик растет. Blackbox тоже заходит на сайт каждые 5 секунд, поэтому число может вырасти больше чем на единицу.
2. [Prometheus Targets](http://localhost:9090/targets) — в группе prometheus одна цель, в blackbox-http три. UP означает, что Prometheus получил метрики.
3. [Grafana](http://localhost:3000) — Dashboards → Blackbox Exporter (HTTP prober) → Last 15 minutes. В HTTP Probe Overview смотрю статус и код ответа, в HTTP Probe Duration время проверки.

Для проверки самих сайтов в [Prometheus](http://localhost:9090/query) выполняю запрос.

```promql
probe_success{job="blackbox-http"}
```

1 означает успешную проверку сайта, 0 означает ошибку. У меня Flask и student.psu.ru вернули 200, а etis.psu.ru на момент проверки был DOWN.

## Ход работы

Docker уже был установлен с прошлой работы. Установил Compose.

```bash
sudo apt update
sudo apt install docker-compose-v2 -y
sudo docker compose version
```

Для первого запуска на новой ВМ копирую проект в свободный каталог.

```bash
git clone https://github.com/nutellus/devops_lab8.git ~/lab8
cd ~/lab8/flask_redis
sudo docker compose config
sudo docker compose up -d --build
```

В [app.py](flask_redis/app.py) при каждом запросе к главной странице увеличиваю значение hits в Redis. В [Dockerfile](flask_redis/Dockerfile) устанавливаю [зависимости](flask_redis/requirements.txt) и запускаю Flask. В [compose.yaml](flask_redis/compose.yaml) пробросил порт 8000 на порт 5000 контейнера web.

Во втором [compose.yaml](monitoring/compose.yaml) описал три сервиса мониторинга. В [prometheus.yml](monitoring/prometheus/prometheus.yml) указал адреса сайтов для проверки через Blackbox. В [datasource.yml](monitoring/grafana/datasource.yml) подключил Prometheus к Grafana.

```bash
cd ~/lab8/monitoring
ip -4 addr show enp0s3
cat prometheus/prometheus.yml
```

Если IP виртуалки отличается от 10.0.2.15, меняю его в адресе Flask в prometheus/prometheus.yml. Порт 8000 оставляю.

```bash
sudo docker compose config
sudo docker compose up -d
```

При смене IP у уже запущенного проекта перечитываю конфиг через `sudo docker compose restart prometheus` из каталога monitoring.

При первом запуске с пустым томом Grafana вхожу под admin с начальным паролем admin и меняю его. В Dashboards → New → Import ввожу 13659, нажимаю Load, выбираю Prometheus и нажимаю Import. На настроенной ВМ дашборд уже сохранен.

## Логи и остановка

```bash
cd ~/lab8/monitoring
sudo docker compose logs --tail=20
sudo docker compose stop

cd ~/lab8/flask_redis
sudo docker compose logs --tail=20
sudo docker compose stop
```
