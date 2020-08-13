В БД есть учётки (логин(роль)):
admin(Administrator = Администратор), librarian(Librarian = Библиотекарь), storekeeper(Storekeeper = Кладовщик), reader(Reader = Читатель) <br/>
У всех пароль 12345

## Api
Авторизация <br/>
`post api/auth/authenticate`  <br/>
`body {login:string,password:string}`

Регистрация  <br/>
`post api/auth/registration`  <br/>
`body {firstName:string,lastName:string,login:string,email:string,password:string}`

***

### Книги
Все <br/>
`get api/books`

По id <br/>
`get api/books/int`

Удаление <br/>
`delete api/books/int` <br/>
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
`get api/authors/int`

Удаление <br/>
`delete api/authors/int` <br/>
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
`get api/genres/int`

Удаление <br/>
`delete api/genres/int` <br/>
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
Список
get api/orders/list

По id
get api/orders/int

Создать заказ
place-orders

Посмотреть свои заказы
user-orders/{userId}

Вернуть книги
return-orders/{userId}

Оформить возвраты
close-orders

Продлить
extend-orders