# container07 Лабораторная работа №7: Создание многоконтейнерного приложения

IA2404 Yakovlev Vladyslav

## Цель работы

Ознакомиться с работой многоконтейнерного приложения на базе docker-compose.

## Задание

Создать php приложение на базе трех контейнеров: nginx, php-fpm, mariadb, используя docker-compose.

## Ход работы

### Сайт на php

В директории containers07 создайте директорию mounts/site. В данную директорию перепишите сайт на php, созданный в рамках предмета по php.

### Конфигурационные файлы

Создать файл .gitignore в корне проекта и добавить в него строки:
```
# Ignore files and directories
mounts/site/*
```

Создать в директории containers07 файл nginx/default.conf со следующим содержимым:
```
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.php;
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    location ~ \.php$ {
        fastcgi_pass backend:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

Создать в директории containers07 файл docker-compose.yml со следующим содержимым:
```
version: '3.9'

services:
  frontend:
    image: nginx:1.19
    volumes:
      - ./mounts/site:/var/www/html
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    ports:
      - "80:80"
    networks:
      - internal
  backend:
    image: php:7.4-fpm
    volumes:
      - ./mounts/site:/var/www/html
    networks:
      - internal
    env_file:
      - mysql.env
  database:
    image: mysql:8.0
    env_file:
      - mysql.env
    networks:
      - internal
    volumes:
      - db_data:/var/lib/mysql

networks:
  internal: {}

volumes:
  db_data: {}
```
- {} - пустой объект (создастся дефолтный экземпляр)

Создать файл mysql.env в корне проекта и добавить в него строки:
```
MYSQL_ROOT_PASSWORD=secret
MYSQL_DATABASE=app
MYSQL_USER=user
MYSQL_PASSWORD=secret
```

### Запуск и тестирование

Запустить контейнеры командой:
```
docker-compose up -d
```

Перейдя по адресу http://localhost можно увидеть рабочий сайт.

![image](./readme_images/site_screen.png)

## Выводы.

Оркестрация: Использование Docker Compose значительно упрощает развертывание, заменяя длинные команды docker run одним конфигурационным файлом.

Управление окружением: Вынос настроек БД в mysql.env позволяет безопасно управлять секретами и менять параметры (пароли, имена баз) без правки кода или YAML-файла.

Персистентность: Использование именованного тома db_data решило проблему потери данных при перезапуске или обновлении контейнера БД.

Комплексность: В данной работе реализована полноценная стековая архитектура (Nginx + PHP + MySQL), где каждый элемент изолирован, но связан через внутреннюю сеть internal.

## Контрольные вопросы

1. В каком порядке запускаются контейнеры?

database -> frontend -> backend

Порядок запуска произвольный, для задания последовательности можно использовать depends_on:

2. Где хранятся данные базы данных?

Данные хранятся в именованном томе (Named Volume) под названием lab7_db_data внутри Docker Desktop.

Внутри контейнера: /var/lib/mysql.


3. Как называются контейнеры проекта?

По умолчанию Docker Compose называет контейнеры по схеме: <имя_директории>-<имя_сервиса>-<номер_экземпляра>.
containers07-frontend-1, containers07-backend-1, containers07-database-1.

4. Вам необходимо добавить еще один файл app.env с переменной окружения APP_VERSION для сервисов backend и frontend. Как это сделать?

Чтобы подключить дополнительный файл с переменными окружения, нужно добавить секцию env_file к обоим сервисам:

```
services:
  frontend:
    env_file:
      - mysql.env
      - app.env
  backend:
    env_file:
      - mysql.env
      - app.env
```