## Эндпоинты:


### Доступные запросы для ролей:

**USER:** только GET-запросы

**ADMIN:** все представленные запросы (GET, POST, PATCH, DELETE)

**Неавторизованный пользователь:** запросы по адресам "/auth/*"

При возникновении ошибок, на запрос возвращается json с ошибкой.
{
    "message": "Email не соответствует формату электронной почты."
}

### Работа с проектами: (http://localhost:8080/project)

**GET-запрос ../projects/all** - вывести все "видимые" проекты: для администратора - все, для обычного пользователя - только те, где он является исполнителем.

**GET-запрос ../projects/find_name/{project_name}** - поиск проекта по названию из доступных пользователю.

**GET-запрос ../projects/find/{project_id}** - поиск проекта по айди из доступных пользователю.

**POST-запрос ../projects/find_person/{person_id}** - вывести все проекты, где пользователь с айди person_id является исполнителем. Используется для фильтрации проектов по сотруднику (доступно администратору).

**POST-запрос ../projects/create** - создать новый проект.

```
{
    "name": "Проект 1"
} - где все поля обязательные
```

**POST-запрос ../projects/{project_id}/person/{person_id}** - назначить пользователя на проект (по айди).

**DELETE-запрос ../projects/{project_id}** - удалить проект по айди.

**DELETE-запрос ../projects/{project_id}/person/{person_id}** - снять пользователя (исключить из исполнителей).

**PATCH-запрос ../projects/{project_id}** - изменить поля проекта по айди.

```
{
    "name": "Проект 1",
    "status": "DONE"
} - где все поля обязательные
```
 
### Авторизация и аутентификация: (http://localhost:8080/auth/)

**POST-запрос ../auth/registration** - регистрация нового пользователя. Возвращается json с jwt-токеном и сущность Пользователя.

```
{
    "name": "Любовь",
    "surname": "Кривенцова",
    "email": "mymail@gmail.com",
    "password": "12lk"
} - где все поля обязательные 
```

Возвращается json с jwt-токеном и сущностью Пользователя.

**POST-запрос ../auth/login** Как и в случае регистрации возвращается json с jwt-токеном, который нужно поместить в раздел Headers: Key - "Authorization"; Value - "Bearer {jwt-token}". Вводить без кавычек, иначе формат не примет. 

```
{
    "username": "mymail@gmail.com",
    "password": "12lk"
} - где все поля обязательные
```

**POST-запрос ../auth/logout** - Покинуть аккаунт. Через час выход из аккаунта совершится автоматически. В этом случае ключ Authorization в Headers нужно убрать (в Postman - снять галочку).

- В процессе входа в аккаунт loginProcessingUrl("/auth/process_login")

- В случае успеха пользователь попадает на defaultSuccessUrl("/project/all")

- При успешном выходе из аккаунта открывается страница logoutSuccessUrl("/auth/login")


### Работа с тасками: (http://localhost:8080/tasks/)

**GET-запрос /tasks/{project_id}** - получить список тасок, принадлежащие проекту с id - project_id

**GET-запрос /tasks/all** - получить список тасок: для обычного пользователя - таски, которые он должен выполнить. Для админа - все таски.

**GET-запрос /tasks/{project_id}** - получить список тасок для человека, принадлежащие проекту с id - project_id

**POST-запрос /tasks/{project_id}** - создать новую таску, добавить ее к проекту с id - project_id

Отправляем следующий JSON:
```
{
    "title": "Посчитать расходы",
    "executerId": "657e63d1763fe9258dc073ce",
    "dateOfDeadline": "23.11.2023 11:30:46"
}
```
В поле executerId передаем id уже существующего человека

**GET-запрос /tasks/{taskId}** - получить таску с id - task_id

**DELETE-запрос /tasks/{project_id}/{task_id}** - удалить таску с id - task_id, принадлежащей проекту  с id - project_id

**PATCH-запрос /tasks/{project_id}/{task_id}** - изменить поля таски с id - task_id, принадлежащей проекту  с id - project_id

Отправляем следующий JSON:
```
{
    "title": "Посчитать расходы",
    "status": "COMPLETE",
    "executerId": "657e63d1763fe9258dc073ce",
    "dateOfDeadline": "23.11.2022 11:30:46"
}
```
Если поле не изменяется, то в JSON передаем те же данные, что уже есть у таски.

### Работа с подтасками:

**GET-запрос /subtasks/{task_id}/subtasks** - получить список подтасок, принадлежащие таске с id - task_id

**POST-запрос /subtasks/{project_id}/{task_id}/add-subtask** - создать новую подтаску, добавить ее к таске с id - task_id, принадлежащей проекту с id - project_id

Отправляем следующий JSON:
```
{
    "title": "Сделать сводку"
}
```

**DELETE-запрос /subtasks/{project_id}/{task_id}/{subtask_id}** - удалить подтаску с id - subtask_id, принадлежащей таске с id - task_id, принадлежащей проекту  с id - project_id

**PATCH-запрос /subtasks/{project_id}/{task_id}/{subtask_id}** - изменить поля подтаски с id - subtask_id, принадлежащей таске с id - task_id, принадлежащей проекту  с id - project_id

```
{
    "title": "Сделать сводку",
    "status": true
}
```
Если поле не меняем - то передаем как есть. Статус true - подтаска выполнена, изначально они создаются с false


### Работа со статистикой (http://localhost:8080/statistics/)

**GET-запрос /statistics/all}** - вывод статистики невыполненный и выполненных задач по каждому проекту


Возвращается JSON:
```
{
    "statistics": [
        {
            "projectName": "Цифровизация",
            "incomplete": 2,
            "complete": 1
        },
        {
            "projectName": "КВПОР",
            "incomplete": 1,
            "complete": 4
        },
        {
            "projectName": "Внедрение ИИ",
            "incomplete": 3,
            "complete": 2
        },
        {
            "projectName": "Графикс",
            "incomplete": 3,
            "complete": 1
        },
   ]
}
```

### Экспорт

**GET-запрос /data/download}** - база данных в формате json загружается в текстовый файл (с именем и расширением, указанным пользователем. По умолчанию - ToDoList.txt)

```
[
    {
        "id": "6586034502bf81310b2db2fe",
        "name": "Эконом",
        "status": "IN_PROGRESS",
        "executors": [
            {
                "id": null,
                "name": "Екатерина",
                "surname": "Смирнова",
                "email": "katy@gmail.com",
                "password": "$2a$10$cggRyKQw3B5LhavYbyjuJuO7Tr1oczFseBF301g6L5cka29Fm4rq6",
                "role": "ROLE_ADMIN"
            },
            {
                "id": null,
                "name": "Дарья",
                "surname": "Потомова",
                "email": "daria@gmail.com",
                "password": "$2a$10$bWOkf9LtR3Bm43EfXbDveOnIjqhpK0Obxf5/KU6Bx3mw5mCPbndeK",
                "role": "ROLE_USER"
            },
            {
                "id": null,
                "name": "Ксения",
                "surname": "Львова",
                "email": "xeniaL@gmail.com",
                "password": "$2a$10$eal.kDdWh.QJwp8uFSSsCOWXUoHHaBd2wdj/OARcGZTLJDyuu8GU2",
                "role": "ROLE_USER"
            }
        ],
        "tasks": [
            {
                "id": "6586034502bf81310b2db2fc",
                "title": "Подсчитать затраты",
                "dateOfCreation": "23.12.2023 00:44:37",
                "dateOfDeadline": "23.11.2023 11:30:46",
                "status": "INCOMPLETE",
                "creator": {
                    "id": null,
                    "name": "Екатерина",
                    "surname": "Смирнова",
                    "email": "katy@gmail.com",
                    "password": "$2a$10$cggRyKQw3B5LhavYbyjuJuO7Tr1oczFseBF301g6L5cka29Fm4rq6",
                    "role": "ROLE_ADMIN"
                },
                "executer": {
                    "id": null,
                    "name": "Ксения",
                    "surname": "Львова",
                    "email": "xeniaL@gmail.com",
                    "password": "$2a$10$eal.kDdWh.QJwp8uFSSsCOWXUoHHaBd2wdj/OARcGZTLJDyuu8GU2",
                    "role": "ROLE_USER"
                },
                "subtasks": [
                    {
                        "id": "6586034502bf81310b2db2f7",
                        "title": "Подсчет бумажек",
                        "dateOfCreation": "23.12.2023 00:44:37",
                        "status": false
                    },
                    {
                        "id": "6586034502bf81310b2db2f8",
                        "title": "Подсчет расходов",
                        "dateOfCreation": "23.12.2023 00:44:37",
                        "status": true
                    },
                    {
                        "id": "6586034502bf81310b2db2f9",
                        "title": "Подписать документы",
                        "dateOfCreation": "23.12.2023 00:44:37",
                        "status": false
                    }
                ]
            },
            {
                "id": "6586034502bf81310b2db2fd",
                "title": "Подключить скрипт",
                "dateOfCreation": "23.12.2023 00:44:37",
                "dateOfDeadline": "23.12.2023 11:30:46",
                "status": "INCOMPLETE",
                "creator": {
                    "id": null,
                    "name": "Екатерина",
                    "surname": "Смирнова",
                    "email": "katy@gmail.com",
                    "password": "$2a$10$cggRyKQw3B5LhavYbyjuJuO7Tr1oczFseBF301g6L5cka29Fm4rq6",
                    "role": "ROLE_ADMIN"
                },
                "executer": {
                    "id": null,
                    "name": "Дарья",
                    "surname": "Потомова",
                    "email": "daria@gmail.com",
                    "password": "$2a$10$bWOkf9LtR3Bm43EfXbDveOnIjqhpK0Obxf5/KU6Bx3mw5mCPbndeK",
                    "role": "ROLE_USER"
                },
                "subtasks": [
                    {
                        "id": "6586034502bf81310b2db2fa",
                        "title": "Инициализировать проект",
                        "dateOfCreation": "23.12.2023 00:44:37",

                        "status": true
                    },
                    {
                        "id": "6586034502bf81310b2db2fb",
                        "title": "Настроить сервер",
                        "dateOfCreation": "23.12.2023 00:44:37",
                        "status": false
                    }
                ]
            }
        ]
    }
]

```

### Импорт
**POST-запрос /data/load}** - база данных загружается из выбранного пользователем (из его файловой системы) текстового файла. Необходимая структура файла приведена в абзаце про Экспорт.
