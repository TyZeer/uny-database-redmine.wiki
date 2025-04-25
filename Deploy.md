▎Деплой приложения uny-redmine-database с MySQL

▎Шаг 1: Установка необходимых инструментов

1. Docker и Docker Compose: Убедитесь, что у вас установлены Docker и Docker Compose. Инструкции можно найти на официальном сайте Docker (https://docs.docker.com/get-docker/).

▎Шаг 2: Настройка MySQL

▎Вариант 1: Запуск MySQL локально

1. Установите MySQL: Следуйте инструкциям по установке MySQL для вашей операционной системы.

2. Создайте базу данных:
   После установки MySQL запустите клиент и создайте базу данных:

   
   CREATE DATABASE redmine_db;
   

3. Настройте соединение: В вашем приложении uny-redmine-database отредактируйте файл application.properties, чтобы настроить соединение с базой данных:

   ```
   spring.datasource.url=jdbc:mysql://localhost:3306/redmine_db
   spring.datasource.username=root
   spring.datasource.password=yourpassword
   spring.jpa.hibernate.ddl-auto=update
   ```

▎Вариант 2: Запуск MySQL через Docker Compose

1. Запустите контейнеры:

   В терминале перейдите в директорию с файлом docker-compose.yml и выполните команду:

   ```bash
   docker-compose up -d
   ```

2. Проверьте, что MySQL работает:

   Вы можете подключиться к MySQL через любой клиент или использовать команду:

   ```bash
   docker exec -it <container_id> mysql -u root -p
   ```

▎Шаг 3: Сборка и запуск приложения в контейнере

1. Соберите приложение с помощью Maven:

   В корневой директории вашего проекта выполните команду:

   ```bash
   mvn clean package
   ```

2. Создайте образ Docker для вашего приложения:

   Выполните команду из директории, где находится ваш Dockerfile:

   ```bash
   docker build -t yourapp .
   ```

3. Запустите приложение в контейнере:

   Если вы используете локальный MySQL, выполните команду:

   ```bash
   docker run -d --name yourapp --network host yourapp
   ```

   Если вы используете MySQL из docker-compose, выполните команду, чтобы указать параметры подключения к базе данных:

   ```bash
   docker run -d --name yourapp --network your_network_name yourapp
   ```

   Замените your_network_name на имя сети, если вы используете пользовательскую сеть.

▎Шаг 4: Проверка работы приложения

После запуска приложения откройте браузер и перейдите по адресу:
```
http://localhost:8080
```

Если всё настроено правильно, вы должны увидеть вашу главную страницу приложения.
