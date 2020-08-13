В БД есть учётки (логин(роль)):
admin(Администратор), librarian(Библиотекарь), storekeeper(Кладовщик), reader(Читатель) <br/>
У всех пароль 12345

## Api
Авторизация
> `post api/auth/authenticate` <br/>
> `body {login:"...",password:"..."}`

Регистрация
post api/auth/registration
body {firstName:"...",lastName:"...",login:"...",email:"...",password:"..."}

Все книги
get api/books

Книга по id
get api/books/{id}

Удаление книги
delete api/books/{id}

Создание книги
post api/books


Обновление книги
put api/books