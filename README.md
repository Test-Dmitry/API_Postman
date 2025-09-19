# Reqres.in & TMDB films API Testing (Postman)

Две коллекции запросов для тестирования публичных API [Reqres.in](https://reqres.in) [MDB films](https://www.themoviedb.org/).  
Сервис используется как учебный ресурс для практики работы с REST API.

## Содержимое коллекции
- **Методы**: GET, POST, PUT, DELETE  
- **Сценарии**: получение списка пользователей, регистрация, авторизация, обновление данных, удаление пользователя  
- **Переменные окружения**: baseURL, userId  
- **Тестовые проверки**: статус-коды, структура JSON, обязательные поля  

## Используемые технологии
- [Postman](https://www.postman.com/) — создание и запуск коллекции  

## Запуск коллекции
1. Склонировать репозиторий:
   ```bash
   git clone https://github.com/username/api-testing-postman.git
   cd api-testing-postman
Импортировать файл collection.json в Postman (File → Import → Upload Files).

2. Запустить запросы внутри Postman.

3. Проверить основные CRUD-операций API.

4. Валидация ответов и статус-кодов.
