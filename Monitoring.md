# Настройка мониторинга

Для мониторинга используется Prometheus + Grafana

## Общая настройка для всех машин

### Установка [Prometheus Node Exporter](https://github.com/prometheus/node_exporter):
1. `sudo useradd --no-create-home --shell /bin/false node_exporter` - добавление нового пользователя
2. `wget https://github.com/prometheus/node_exporter/releases/download/v1.2.2/node_exporter-1.2.2.linux-amd64.tar.gz`
3. `tar -xvzf node_exporter-1.2.2.linux-amd64.tar.gz`
4. `sudo cp node_exporter-1.2.2.linux-amd64/node_exporter /usr/local/bin/`
5. `rm tar -xvzf node_exporter-1.2.2.linux-amd64.tar.gz`
6. `rm tar -xvzf node_exporter-1.2.2.linux-amd64`
7. `sudo ufw allow 9100/tcp` - заранее открываем порт
8. `sudo mkdir /etc/node_exporter`

#### Конфигурация доступа
Вот тут `sudo vim /etc/node_exporter/web.yml`
```
basic_auth_users:
  dusic: bcryptedpassword
```

#### Конфигурация демона
Вот тут: `sudo vim /etc/systemd/system/node_exporter.service`
```
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter --web.config=/etc/node_exporter/web.yml

[Install]
WantedBy=default.target
```

#### Запуск демона

```
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl status node_exporter
sudo systemctl enable node_exporter
```

## Установка Prometheus

1. `sudo useradd --no-create-home --shell /bin/false prometheus`
2. `wget https://github.com/prometheus/prometheus/releases/download/v2.30.0/prometheus-2.30.0.linux-amd64.tar.gz`
3. `tar -xvzf prometheus-2.30.0.linux-amd64.tar.gz`
4. `sudo cp prometheus-2.30.0.linux-amd64/prometheus /usr/local/bin/`
5. `sudo cp prometheus-2.30.0.linux-amd64/promtool /usr/local/bin/`

WIP