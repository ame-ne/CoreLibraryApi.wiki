В БД есть учётки (логин(роль)):
admin(Administrator = Администратор), librarian(Librarian = Библиотекарь), storekeeper(Storekeeper = Кладовщик), reader(Reader = Читатель) <br/>
У всех пароль 12345

## Api
Авторизация <br/>
`post api/auth/authenticate`  <br/>
`body {"login":string,"password":string}`

Регистрация  <br/>
`post api/auth/registration`  <br/>
`body {"firstName":string,"lastName":string,"login":string,"email":string,"password":string}`

Список пользователей (доступно администратору) <br/>
`get api/users`

Получить пользователя по id (доступно администратору) <br/>
`get api/users/id:int`

***

### Книги
Все <br/>
`get api/books`

По id <br/>
`get api/books/id:int`

Удаление <br/>
`delete api/books/id:int` <br/>
Доступно ролям Administrator, Storekeeper

Создание <br/>
`post api/books`  <br/>
`body {"title":string,"count":int,"bookAuthors":[{"authorId":int,"bookId":int}],"bookGenres":[{"genreId":int,"bookId":int}],"attachments":[{"name":string,"type":1,"isMain":bool,"isPreview":bool,"blobId":int}]}` <br/>
Доступно ролям Administrator, Storekeeper

Обновление <br/>
`put api/books`  <br/>
`body {"id":int,"title":string,"count":int,"bookAuthors":[{"authorId":int,"bookId":int}],"bookGenres":[{"genreId":int,"bookId":int}],"attachments":[{"name":string,"type":1,"isMain":bool,"isPreview":bool,"blobId":int}]}` <br/>
Доступно ролям Administrator, Storekeeper

***

### Авторы
Все <br/>
`get api/authors`

По id <br/>
`get api/authors/id:int`

Удаление <br/>
`delete api/authors/id:int` <br/>
Доступно ролям Administrator, Storekeeper

Создание <br/>
`post api/authors`  <br/>
`body {"fio":string}` <br/>
Доступно ролям Administrator, Storekeeper

Обновление <br/>
`put api/authors`  <br/>
`body {"id":string,"fio":string}` <br/>
Доступно ролям Administrator, Storekeeper

***
### Жанры
Все <br/>
`get api/genres`

По id <br/>
`get api/genres/id:int`

Удаление <br/>
`delete api/genres/id:int` <br/>
Доступно ролям Administrator, Storekeeper

Создание <br/>
`post api/genres`  <br/>
`body {"title":string}` <br/>
Доступно ролям Administrator, Storekeeper

Обновление <br/>
`put api/genres`  <br/>
`body {"id":string,"title":string}` <br/>
Доступно ролям Administrator, Storekeeper

***
### Заказы
Список (все заказы) <br/>
`get api/orders/list` <br/>
Доступно ролям Administrator,Librarian <br/>

По id <br/>
`get api/orders/id:int` <br/>
Доступно ролям Administrator,Librarian

Одобрить заказы <br/>
`post api/orders/add-orders` <br/>
`body [orderId:int]` <br/>
Доступно ролям Administrator,Librarian

Создать заказы <br/>
`post api/orders/place-orders` <br/>
`body [{"bookId":int,"userId":int}]` <br/>

Посмотреть свои заказы <br/>
`get api/orders/user-orders/userId:int`

Вернуть книги <br/>
`post api/orders/return-orders/userId:int` <br/>
`body [orderId:int]` <br/> 

Оформить возвраты <br/>
`post api/orders/close-orders` <br/>
`body [orderId:int]` <br/> 
Доступно ролям Administrator,Librarian

Продлить <br/>
`post api/orders/extend-orders` <br/>
`body [orderId:int]` <br/>
Доступно ролям Administrator,Librarian

Процесс:
1. Заказы создаются в статусе "Ожидает подтверждения" (place-orders)
1. Библиотекарь переводит заказы в статус "Одобрен" (add-orders)
1. Библиотекарь может продлить дату возврата заказов (extend-orders)
1. Пользователь переводит заказы в статус "Возврат" (return-orders)
1. Библиотекарь удаляет заказы в статусе "Возврат" (close-orders)

***
### Вложения
Получить Blob <br/>
`get api/attachments/id:int`

Загрузить Blob <br/>
`post api/attachments/upload` <br/>
`form-data 'file':File` <br/>
Доступно ролям Administrator, Storekeeper