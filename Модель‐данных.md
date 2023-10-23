# Нереляционная модель
##Графическое представление модели

<ссылка на картинку>
## Описание назначений коллекций

БД содержит 4 коллекции:

#### Person

_id - уникальный идентификатор, 8b <br/>
name - Имя, 50b <br/>
surname - Фамилия, 50b <br/>
email -  почта пользователя, 50b <br/>
password - пароль пользователя, 50b <br/>
role - роль пользователя, 15b <br/>

Один элемент занимает 223b

#### Project

_id - уникальный идентификатор, 8b <br/>
name - название проекта, 100b <br/>
tasks - список задач 127b <br/>
* _id - уникальный идентификатор, 8b <br/>
* title - заголовок задачи, 100b <br/>
* dateOfDeadline - дата дедлайна, 4b <br/>
* status - статус задачи, 15b<br/>

executers - исполнители, 123b <br/>
* _id - уникальный идентификатоp, 8b <br/>
* name - Имя, 50b <br/>
* surname - Фамилия, 50b <br/>
status - статсу проекта ("В процессе"/"завершен"), 15b <br/>

Один элемент занимает 373b

#### Task

_id - уникальный идентификатор, 8b <br/>
title - заголовок задачи, 100b <br/>
dateOfCreation - дата создания задачи, 4b <br/>
dateOfDeadline - дата дедлайна, 4b <br/>
creater - создатель задачи, 108b
* _id - уникальный идентификатор, 8b <br/>
* name - Имя, 50b
* surname - Фамилия, 50b

executer - исполнитель задачи, 108b
* _id - уникальный идентификатор 8b <br/>
* name - Имя, 50b <br/>
* surname - Фамилия, 50b <br/>
status - статус задачи, 15b<br/>
subTasks - список подзадач 73b <br/>
* _id - уникальный идентификатор, 8b <br/>
* title - заголовок подзадачи, 50b <br/>
* status - статус, 15b

Один элемент занимает 420b

#### Subtask

_id - уникальный идентификатор, 8b <br/>
title - заголовок подзадачи, 50b <br/>
dateOfCreation - дата создания подзадачи, 4b <br/>
status - статус, 15b <br/>

Один элемент занимает 77b


Пример модели:
/тут ссылка на джейсон/

## Оценка удельного объема информации, хранимой в моделе

Оценки удельного объема информации для каждой модели были представлены в предыдущем пункте.

## Избыточность модели

Моделирование системы с 20 пользователями, 10 проектами, 100 задач и 150 подзадач - 61740b = 60,3 Mb - это фактический объем информации.

Посчитаем чистый объем:
20 * 267 + 10 * 420 + 100 * 460 + 150 * 90 = 69040b = 67.4 Mb

Выразим объем модели через количество задач, на каждый проект приходится по 30 задач, на каждую задачу - 2 подзадчи на каждый проект - по 7 человек. Тогда получим линейную зависимость, равную $V_d(p) = 373 + p/30(420) + p/60(77) = 388p$

Избыточность модели равна:
$V_d(p) = {{373 + p/30(420) + p/60(77)}\over{123 + p/30(420) + p/60(77)}}= {388 \over 138}$ = 2.8

## Направление роста модели при увеличении количества объектов каждой сущности

Размер базы данных растет линейно по каждому параметру.

## Запросы
Поиск пользователя при авторизации:
```
db.user.findOne({email:email, password: password})
```

Поиск всех актуальных проектов:
```
db.project.find({$where: function(){
  return obj.status == "ACTIVE"
}})
```

Поиск задач с близким дедлайном:
```
db.task.find({
  $expr: { $lt: [
      { $subtract: ["$dateOfDeadline", new Date()] },]}})
```

Поиск всех выполненных задач:
```
db.task.find({$where: function(){
  return obj.status == "COMPLETED"
}})
```

Поиск всех задач, назначенных определенному работнику:
```
var personId = ObjectId("yourPersonId");
db.Person.aggregate([
  {$match: {_id: personId}},
  {$lookup: {from: "Task", localField: "_id", foreignField: "executer", as: "tasks"}},
  {$project: {_id: 1,name: 1, surname: 1, email: 1, tasks: "$tasks"}}]);
```

Удалить задачу по её названию:
```
db.task.delete({name: name})
```

# Нереляционная модель
## Графическое представление
<ссылка на картинку>

## Описание
Person:
* id: уникальный идентификатор int64 - 8b
* name: varchar (50 символов) - 50b
* surname: varchar (50 символов) - 50b
* email: varchar (50 символов) - 50b
* password: varchar (50 символов) - 50b
* role: varchar (15 символов) - 15b
Один элемент занимает 223b

Project:
* id: int64 - 8b
* name: varchar (100 символов) - 100b
* status: varchar (15 символов) - 15b
Один элемент занимает 123b

Task:
* id: int64 - 8b
* title: varchar (100 символов) - 100b
* dateOfCreation: timestamp - 4b
* dateOfDeadline: timestamp - 4b
* project_id: int64 - 8b
* creater_id: int64 - 8b
* executer_id: int64 - 8b
* status: varchar (15 символов) - 15b
Один элемент занимает 155b

Subtask:
* id: int64 - 8b
* title: varchar (50 символов) - 50b
* dateOfCreation: timestamp - 4b
* task_id: int64 - 8b
* status: bool - 1b
Один элемент занимает 71b

Executers
* person_id: int64 - 8b
* project_id: int64 - 8b
Один элемент занимает 16b

Моделирование приложения ToDo с 10 проектами, 20 пользователями (в среднем каждый пользователь числится на 2х проектах), 100 задачами и 150 подзадачами - 18530 ~ 18,53 Kb
## SQL Запросы
Поиск пользователя при авторизации:
```
SELECT * FROM Person WHERE email = email AND password = password;
```

Поиск всех актуальных проектов:
```
SELECT * FROM Project WHERE status = "IN PROGRESS";
```

Поиск задач с близким дедлайном:
```
SELECT * FROM Task WHERE dateOfDeadline > NOW() AND dateOfDeadline < DATE_ADD(NOW(), INTERVAL 24 HOUR);
```

Поиск всех выполненных задач:
```
SELECT * FROM Task WHERE status = "COMPLETED"
```

Поиск всех задач, назначенных определенному работнику:
```
SELECT Task.*
FROM Task
JOIN Person ON Task.executer = Person.id
WHERE Person.email = 'specific_email@example.com'';
```

Удалить задачу по её названию:
```
DELETE FROM Task WHERE title = 'specific_title';
```

# Сравнение моделей
# Вывод