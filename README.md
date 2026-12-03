# qa-jsonplaceholder-post-requests
# POST-запросы: учебный проект

Учебный репозиторий для практики отправки **POST-запросов** в REST API.
Запросы выполняются в Postman, проверки написаны во вкладке Tests,
результаты зафиксированы скриншотами.

## Что такое POST-запрос

**POST** — HTTP-метод для создания нового ресурса. В отличие от GET,
данные передаются не в URL, а в **теле запроса (body)** — обычно в формате JSON:

    POST https://jsonplaceholder.typicode.com/posts
    Body:
    {
        "title": "Новый пост!",
        "body": "Привет! Рада с тобой поработать!"
    }

Успешный ответ на создание ресурса — не `200 OK`, а **201 Created**.

## Стек

- Postman (запросы, тесты в табе Tests)
- JSONPlaceholder — публичный фейковый REST API: https://jsonplaceholder.typicode.com/

## Как запустить

1. Склонируйте репозиторий или скачайте файлы.
2. Откройте Postman → Import → выберите `JSONPlaceholder.postman_collection.json`.
3. Откройте запрос «Создание поста» — тело запроса находится в табе Body → raw → JSON.
4. Нажмите Send — результат смотрите в Body, Status и Test Results.

## Проверенные кейсы

| Кейс                  | Тело запроса                       | Ожидание                          |
|-----------------------|------------------------------------|-----------------------------------|
| POST с телом          | title и body на русском            | 201 Created, id: 101, поля echoed |
| POST без тела         | пустой body                        | 201 Created с дефолтными полями   |

## Наблюдения

- JSONPlaceholder — учебный API: он **не сохраняет** созданный пост по-настоящему,
  а возвращает заглушку с новым `id: 101`. В реальном API стоит проверять,
  что ресурс действительно создался (например, повторным GET).
- POST с пустым телом всё равно возвращает `201 Created` — сам по себе это
  не баг, но важное наблюдение о поведении сервера: валидация на обязательные
  поля в учебном API отсутствует.

## Проверки (Tests)

- статус-код `201 Created`;
- ответ содержит отправленные поля `title` и `body`;
- в ответе появился новый `id`;
- время ответа меньше 1000 мс.

## Скриншоты

<img width="907" height="1096" alt="screenshotsjsonplaceholder-docs-routes png" src="https://github.com/user-attachments/assets/79140bf7-188f-4600-9750-2ba5b8c27dd5" />
<img width="3440" height="1440" alt="screenshotspost-with-body png" src="https://github.com/user-attachments/assets/5f143a41-ef09-4eb1-a686-79b474687d88" />
<img width="3440" height="1439" alt="screenshotspost-empty-body png" src="https://github.com/user-attachments/assets/4ca4a6bd-258e-4a93-995b-c4dc1b9d78b7" />



## Лицензия

MIT
