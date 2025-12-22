# ЛР 3. HA Postgres Cluster

## Цель работы

Целью лабораторной работы является развертывание и настройка 
высокодоступного кластера PostgreSQL с использованием Patroni 
для управления репликацией и выбора лидера, Zookeeper в роли DCS,
а также HAProxy в качестве точки входа и балансировщика трафика.
Также в рамках работы проверяется механизм автоматического failover
при отказе master-ноды.

### Используемые технологии

- Docker, Docker Compose — контейнеризация и оркестрация
- PostgreSQL 15 — СУБД
- Patroni — управление HA-кластером Postgres
- Zookeeper — Distributed Configuration Store (DCS)
- HAProxy — балансировщик и entrypoint для БД

### Архитектура решения

Кластер состоит из двух узлов PostgreSQL (pg-master и pg-slave),
управляемых Patroni. Patroni использует Zookeeper для хранения
состояния кластера и выбора лидера (master).

HAProxy используется как единая точка входа (entrypoint) в БД
и автоматически перенаправляет клиентские подключения
на текущую master-ноду.

При отказе master-ноды Patroni выполняет автоматический failover,
а HAProxy начинает направлять трафик на новую master-ноду.


## Часть 1. Развертывание Postgres

Для развертывания кластера был подготовлен кастомный Docker-образ,
содержащий PostgreSQL и Patroni, так как Patroni требует прямого
доступа к бинарным файлам Postgres:

### Dockerfile

В Dockerfile используется базовый образ `postgres:15`.
Дополнительно устанавливаются зависимости, необходимые для работы Patroni,
после чего создается Python virtualenv и устанавливается Patroni с поддержкой Zookeeper.

[Dockerfile](./Dockerfile)

### docker-compose.yml

В docker-compose.yml описаны следующие сервисы:
- `pg-master` — первая нода PostgreSQL
- `pg-slave` — вторая нода PostgreSQL
- `zoo` — сервис Zookeeper для хранения состояния кластера

Каждая нода Postgres запускается с собственной конфигурацией Patroni
(postgres0.yml и postgres1.yml).

[docker-compose.yml](./docker-compose.yml)


Кластер был запущен командой:

```bash
docker-compose up -d
```
<img width="1280" height="808" alt="image" src="https://github.com/user-attachments/assets/18019648-2565-4f77-bcaa-500bf5c073bd" />

После запуска в логах Patroni можно увидеть,
что одна из нод была автоматически выбрана лидером (master),
а вторая переведена в режим replica.

```bash
docker logs pg-master
docker logs pg-slave
docker logs zoo
```
<img  alt="image" src="https://github.com/user-attachments/assets/b4eacbfa-f312-4ce3-bad4-f43f4fc835ec" />

<img alt="image" src="https://github.com/user-attachments/assets/855a98bb-3fe6-457d-ad41-fda71a3b3b0e" />


## Часть 2. Проверяем репликацию

На master-ноде была создана таблица и добавлены тестовые данные.
После этого было проверено, что:
- данные автоматически появились на slave-ноде
- любые попытки записи на slave завершаются ошибкой,
  так как она работает в режиме read-only

[postgresql0](./postgres0.yml)
[postgresql1](./postgres1.yml)

```bash
psql -h 127.0.0.1 -p 5433 -U postgres -d postgres
```
```
![](<img width="1280" height="804" alt="image" src="https://github.com/user-attachments/assets/f55f8c02-eb03-4fb2-98c6-8672a2c2d101" />
)
```

Подключение к postgres1:
```bash
psql -h 127.0.0.1 -p 5434 -U postgres -d postgres
```

Далее делаем таблицу и добавляем несколько записей на master ноде, после чего смотрим содержимое.
Можно попробовать её изменить на слейв ноде:

![Попытка удаления записи из слейв ноды]()

## Часть 3. Делаем высокую доступность

Для обеспечения высокой доступности был добавлен сервис HAProxy,
который используется как единая точка входа в БД.

HAProxy настроен на регулярную проверку состояния нод через HTTP API Patroni
(порт 8008). В качестве backend-серверов указаны обе ноды Postgres.

[haproxy.cfg](./haproxy.cfg)

![]<img width="1279" height="809" alt="image" src="https://github.com/user-attachments/assets/46289056-3d3c-4294-a67c-2f865802fa2b" />

![]<img width="1280" height="802" alt="image" src="https://github.com/user-attachments/assets/a9a80507-82f5-4337-8866-08f851a54612" />

![]<img width="1280" height="801" alt="image" src="https://github.com/user-attachments/assets/288a0647-4536-48f7-b851-221b41e387cc" />


Обновим файл [docker-compose.yml](./docker-compose.yml). После перезапуска pg-slave снова станет master нодой:

pg-master:
<img width="1280" height="792" alt="image" src="https://github.com/user-attachments/assets/16bde63d-9e34-4abb-b7bb-110e0f2a375b" />

pg-slave:
<img width="1280" height="709" alt="image" src="https://github.com/user-attachments/assets/cd57a730-473f-42eb-83c3-148f4679dee1" />

zoo:
<img width="1259" height="247" alt="image" src="https://github.com/user-attachments/assets/e464e5c2-c804-4988-8284-377627d0eb51" />

haproxy:

Осуществим попытку подключения к базе через HAProxy, поймаем редирект на pg-slave:

<img width="1280" height="805" alt="image" src="https://github.com/user-attachments/assets/42ca9e8c-883f-4f2b-97ff-165c3d96550d" />

## Задание

### Описание задания

Любым способом выключаем доступ до ноды, которая сейчас является мастером (например, через docker stop). Некоторое время ждем, после этого анализируем логи и так же пытаемся считать/записать что-то в БД через entrypoint подключение. Затем необходимо расписать, получилось или нет, а так же объяснить, что в итоге произошло после принудительного выключения мастера (со скриншотами)

### Симуляция отказа master-ноды

Для проверки отказоустойчивости была принудительно остановлена
нода, выполнявшая роль master:

```bash
docker stop pg-slave
```
<img width="1280" height="824" alt="image" src="https://github.com/user-attachments/assets/6d590ea6-b139-4f8e-bd1b-539f97164709" />

После отключения master-ноды Patroni автоматически выполнил failover,
и вторая нода была переведена в роль master.
HAProxy обнаружил изменение состояния и начал направлять
входящие подключения на новую master-ноду

pg-master:


haproxy:


Подключение через HAProxy:


<img width="1280" height="804" alt="image" src="https://github.com/user-attachments/assets/62ec01b5-7994-4def-b556-7e017ef1b334" />

Подключение к базе данных через HAProxy осталось доступным,
операции чтения и записи выполнялись успешно,
что подтверждает корректную работу механизма высокой доступности.

## Выводы

В ходе лабораторной работы был развернут высокодоступный кластер PostgreSQL.
Были успешно настроены:
- репликация данных
- автоматический failover
- единая точка входа через HAProxy

При отказе master-ноды кластер продолжает работу без потери доступности,
что подтверждает корректную настройку Patroni и HAProxy.



## Ответы на вопросы

1. *Порты 8008 и 5432 вынесены в разные директивы, expose и ports. По сути, если записать 8008 в ports, то он тоже станет exposed. В чем разница?*

> EXPOSE порты не публикуются на хосте, они будут доступны только связанным службам Docker-Compose, а порты прописанные в `ports` будут открыты на хост-машине.
> EXPOSE носит декларативный характер и используется для документации
и взаимодействия между контейнерами.

2. *При обычном перезапуске композ-проекта, будет ли сбилден заново образ? А если предварительно отредактировать файлы postgresX.yml? А если содержимое самого Dockerfile? Почему?*

> Eсли изменить содержимое Dockerfile образ не будет сбилден заново, для пересборки образа нужно использовать флаг `--build`. При обычном перезапуске проекта пересборки образа не будет, потому что Docker-Compose использует существующий образ, если он есть. При изменении конфигов postgresX.yml пересборки образа не будет, потому что они монтированы как тома, то есть эти файлы копируются в ранее созданный образ.
> Docker пересобирает образ только при изменении Dockerfile или при явном указании флага --build.