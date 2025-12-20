# Лабораторная работа №1
## Loki + Zabbix + Grafana
### Команда №2
### Цель работы

Подключить мониторинг и логирование к тестовому сервису Nextcloud, а также выполнить визуализацию данных с использованием Grafana.

### Ход выполнения работы
#### 1. Развёртывание сервисов с помощью Docker Compose
Был создан файл docker-compose.yml, который описывает инфраструктуру лабораторной работы и содержит все необходимые сервисы:

- Nextcloud (тестовое приложение)
- Loki (хранилище логов)
- Promtail (сборщик логов)
- Grafana (визуализация)
- Zabbix + PostgreSQL (мониторинг)

Данный файл позволяет развернуть весь стек в изолированной Docker-среде одной командой, что упрощает запуск и повторяемость эксперимента.


```yaml
 services:
  nextcloud:
    image: nextcloud:29.0.6
    container_name: nextcloud # на это имя будет завязана настройка забикса далее, так что лучше не менять
    ports:
      - "8080:80"
    volumes:
      - nc-data:/var/www/html/data

  loki: # сервис-обработчик логов
    image: grafana/loki:2.9.0
    container_name: loki
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml # запуск с дефолтным конфигом

  promtail: # сервис-сборщик логов
    image: grafana/promtail:2.9.0
    container_name: promtail
    volumes:
      - nc-data:/opt/nc_data # та же самая директория, которая монтируется в Nextcloud
      - ./promtail_config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml

  grafana: # сервис визуализации
    environment:
      - GF_PATHS_PROVISIONING=/etc/grafana/provisioning
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
    command: /run.sh
    image: grafana/grafana:11.2.0
    container_name: grafana
    ports:
      - "3000:3000"

  postgres-zabbix:
    image: postgres:15
    container_name: postgres-zabbix
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
    volumes:
      - zabbix-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "zabbix"]
      interval: 10s
      retries: 5
      start_period: 5s

  zabbix-server:
    image: zabbix/zabbix-server-pgsql:ubuntu-6.4-latest # непосредственно бэкенд забикса
    container_name: zabbix-back
    ports:
      - "10051:10051"
    depends_on:
      - postgres-zabbix
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
      DB_SERVER_HOST: postgres-zabbix

  zabbix-web-nginx-pgsql:
    image: zabbix/zabbix-web-nginx-pgsql:ubuntu-6.4-latest # фронтенд забикса
    container_name: zabbix-front
    ports:
      - "8082:8080"
    depends_on:
      - postgres-zabbix
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
      DB_SERVER_HOST: postgres-zabbix
      ZBX_SERVER_HOST: zabbix-back

 volumes:
  nc-data:
  zabbix-db:

```
Далее был создан файл promtail_config.yml, который используется для настройки Promtail. В нём описывается, на каком порту работает сервис, где хранить информацию о позициях чтения логов, из каких файлов забирать логи и в какой Loki-эндпоинт их отправлять.

```yaml
 server:
  http_listen_port: 9080
  grpc_listen_port: 0

 positions:
  filename: /tmp/positions.yaml

 clients:
  - url: http://loki:3100/loki/api/v1/push

 scrape_configs:
  - job_name: system
    static_configs:
      - targets:
          - localhost
        labels:
          job: nextcloud_logs
          __path__: /opt/nc_data/*.log
```
После подготовки конфигурационных файлов был выполнен запуск окружения с помощью docker-compose.

![Запущенные контейнеры](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/1.png)

Все контейнеры успешно перешли в состояние Up, что свидетельствует о корректном запуске сервисов.

Далее была выполнена инициализация Nextcloud через веб-интерфейс, доступный по адресу http://localhost:8080. На данном этапе создаётся учётная запись администратора, а также происходит первичная настройка базы данных и служебных таблиц.

![некстклауд](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/2.png)
![некстклауд](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/2.1.png)

После завершения установки была выполнена проверка наличия логов Nextcloud.

 ![логи](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/3.png)
 ![логи](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/4.png)

Затем была выполнена проверка логов Promtail, чтобы убедиться, что нужный лог-файл был корректно подхвачен и отправляется в Loki.

 ![промтаил](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/5.png)

На этом этапе можно сделать вывод, что система логирования настроена корректно.


## Мониторинг

Следующим шагом стала настройка мониторинга с использованием Zabbix. Для этого был выполнен вход в веб-интерфейс Zabbix по адресу http://localhost:8082 с использованием стандартных учётных данных Admin / zabbix. После успешной авторизации был выполнен переход в интерфейс системы мониторинга.

 ![забикс](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/6.png)


В разделе Data Collection → Templates был импортирован шаблон template.yml, который описывает HTTP-проверку сервиса Nextcloud и обработку его состояния.

```yaml
zabbix_export:
  version: '6.4'
  template_groups:
    - uuid: a571c0d144b14fd4a87a9d9b2aa9fcd6
      name: Templates/Applications
  templates:
    - uuid: a615dc391a474a9fb24bee9f0ae57e9e
      template: 'Test ping template'
      name: 'Test ping template'
      groups:
        - name: Templates/Applications
      items:
        - uuid: a987740f59d54b57a9201f2bc2dae8dc
          name: 'Nextcloud: ping service'
          type: HTTP_AGENT
          key: nextcloud.ping
          value_type: TEXT
          trends: '0'
          preprocessing:
            - type: JSONPATH
              parameters:
                - $.body.maintenance
            - type: STR_REPLACE
              parameters:
                - 'false'
                - healthy
            - type: STR_REPLACE
              parameters:
                - 'true'
                - unhealthy
          url: 'http://{HOST.HOST}/status.php'
          output_format: JSON
          triggers:
            - uuid: a904f3e66ca042a3a455bcf1c2fc5c8e
              expression: 'last(/Test ping template/nextcloud.ping)="unhealthy"'
              recovery_mode: RECOVERY_EXPRESSION
              recovery_expression: 'last(/Test ping template/nextcloud.ping)="healthy"'
              name: 'Nextcloud is in maintenance mode'
              priority: DISASTER
```
![промтаил](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/7.png)
![промтаил](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/8.png)
![промтаил](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/9.png)

Для корректной работы HTTP-проверки Nextcloud было необходимо разрешить обращение по имени nextcloud, после чего был создан хост и привязан импортированный шаблон.

![10](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/10.png)
![11](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/11.png)
![12](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/12.png)

После этого в разделе Monitoring - Latest Data появились данные о состоянии сервиса.

![13](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/13.png)

Для проверки работы триггеров был включён режим обслуживания (maintenance mode).

![14](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/14.png)

Zabbix корректно зафиксировал проблему.

![15](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/15.png)

После отключения режима обслуживания проблема была автоматически переведена в статус решённой.


![16](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/16.png)

![17](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/17.png)

Это подтверждает корректную работу системы мониторинга и триггеров.

## Визуализация

Для интеграции Grafana и Zabbix был установлен плагин alexanderzobnin-zabbix-app, после чего контейнер Grafana был перезапущен.

![18](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/18.png)

Далее был выполнен вход в Grafana по адресу http://localhost:3000.
 
![19](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/19.png)

В разделе Administration - Plugins был активирован плагин Zabbix.

![20](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/20.png)

После этого были добавлены источники данных Loki и Zabbix.

![21](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/21.png)
![22](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/22.png)

В разделе Explore были проверены запросы к Loki и Zabbix, что позволило убедиться в корректном поступлении данных.

![23](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/23.png)
![24](https://github.com/may-na/ComputerNetworks/blob/main/Lab2https://github.com/may-na/ComputerNetworks/blob/main/Lab2/24.png)

## "Поиграться" с запросами

В Loki были выполнены запросы с фильтрацией логов по ошибкам за расширенный временной диапазон.

![25](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/25.png)

Для Zabbix выполнен запрос к элементу Nextcloud: ping service, который возвращает текущее состояние сервиса (healthy / unhealthy). И проверка триггера, был включен maintenance mode, значение стало unhealthy, затем мод выкличили и снова стало healthy.

![26](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/26.png)
![27](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/27.png)
![28](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/28.png)

## Построение Дашбордов

Для создания дашбордов был использован раздел Dashboards - New Dashboard.

![29](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/29.png)

### Zabbix состояния

На основе значений healthy / unhealthy был создан дашборд в виде цветовой плашки, отражающей текущее состояние сервиса.

![30](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/30.png)
![31](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/31.png)

### Таблица логов Loki

Для Loki был создан дашборд в виде таблицы, отображающей логи Nextcloud.

![32](https://github.com/may-na/ComputerNetworks/blob/main/Lab2/32.png)

## Ответы на вопросы

### Чем SLO отличается от SLA?

SLA - это формальное обязательство перед пользователем по уровню доступности сервиса, нарушение которого может повлечь санкции.

SLO - это внутренняя цель команды, определяющая желаемый уровень качества сервиса без юридических последствий.

### Чем отличается инкрементальный бэкап от дифференциального?

Инкрементальный бэкап сохраняет изменения с момента последнего бэкапа любого типа.
Дифференциальный бэкап сохраняет все изменения с момента последнего полного бэкапа.

### В чём разница между мониторингом и observability?

Мониторинг предназначен для обнаружения известных проблем и контроля состояния системы.
Observability позволяет анализировать причины возникновения проблем за счёт метрик, логов и трассировок.
