# ЗВІТ
до лабораторної роботи № 6
**Тема:** Робота з СУБД MongoDB та реалізація операцій
з дисципліни «Системне програмування»

**Виконав:** студент 3 курсу, групи ІПЗ-21, Дмитрук Дмитро Дмитрович
**Перевірив:** Мельник В.М.

**Мета:** Освоїти принципи роботи з NoSQL документо-орієнтованою базою даних MongoDB, навчитися виконувати базові операції створення, читання, оновлення та видалення документів, опанувати механізми запитів та індексування.

---

### Хід роботи

#### 1. Встановлення та налаштування (Рівень 1)
Було встановлено MongoDB Community Server, консольний клієнт `mongosh` та графічний інтерфейс MongoDB Compass. За допомогою Compass здійснено підключення до локального сервера (`localhost:27017`).

![Підключення через Compass](screenshots/lab6_sql_compas.png)

#### 2. Створення бази та CRUD операції (Рівень 1)
Створено базу даних `library`. У кожну колекцію (`books`, `authors`, `users`) додано по 10 документів. Документи містять різні структури: масиви та вкладені об'єкти.

**Створення та заповнення бази:**
```javascript
use library

// Створення 10 авторів
db.authors.insertMany([
  { _id: 1, name: "Тарас Шевченко", birth_year: 1814, nationality: "український" },
  { _id: 2, name: "Леся Українка", birth_year: 1871, nationality: "український" },
  { _id: 3, name: "Іван Франко", birth_year: 1856, nationality: "український" },
  { _id: 4, name: "Михайло Коцюбинський", birth_year: 1864, nationality: "український" },
  { _id: 5, name: "Панас Мирний", birth_year: 1849, nationality: "український" },
  { _id: 6, name: "Григорій Квітка-Основ'яненко", birth_year: 1778, nationality: "український" },
  { _id: 7, name: "Василь Стефаник", birth_year: 1871, nationality: "український" },
  { _id: 8, name: "Ольга Кобилянська", birth_year: 1863, nationality: "український" },
  { _id: 9, name: "Микола Хвильовий", birth_year: 1893, nationality: "український" },
  { _id: 10, name: "Юрій Яновський", birth_year: 1902, nationality: "український" }
]);
```
// Створення 10 книг (з масивами)
```
db.books.insertMany([
  { title: "Кобзар", author_id: 1, year: 1840, pages: 238, genres: ["поезія", "романтизм"], available: true },
  { title: "Лісова пісня", author_id: 2, year: 1911, pages: 128, genres: ["драма", "феєрія"], available: true },
  { title: "Захар Беркут", author_id: 3, year: 1883, pages: 256, genres: ["історичний роман"], available: false },
  { title: "Тіні забутих предків", author_id: 4, year: 1911, pages: 96, genres: ["повість", "романтизм"], available: true },
  { title: "Хіба ревуть воли, як ясла повні", author_id: 5, year: 1880, pages: 384, genres: ["роман", "реалізм"], available: true },
  { title: "Каменярі", author_id: 3, year: 1878, pages: 64, genres: ["поезія"], available: true },
  { title: "Конотопська відьма", author_id: 6, year: 1837, pages: 112, genres: ["повість", "містика"], available: true },
  { title: "Маруся", author_id: 6, year: 1834, pages: 96, genres: ["повість", "сентименталізм"], available: false },
  { title: "Камінний хрест", author_id: 7, year: 1900, pages: 48, genres: ["новела", "реалізм"], available: true },
  { title: "Intermezzo", author_id: 4, year: 1909, pages: 72, genres: ["повість", "імпресіонізм"], available: true }
]);
```

// Створення 10 користувачів (з вкладеними об'єктами)
```
db.users.insertMany([
  { username: "ivan", email: "ivan@i.ua", borrowed_books: ["Кобзар"], address: { city: "Київ", zip: 01001 }, status: "active" },
  { username: "maria", email: "maria@i.ua", borrowed_books: ["Лісова пісня"], address: { city: "Луцьк", zip: 43000 }, status: "active" },
  { username: "oleksandr", email: "alex@i.ua", borrowed_books: [], address: { city: "Львів", zip: 79000 }, status: "active" },
  { username: "anna", email: "anna@i.ua", borrowed_books: ["Тіні забутих предків", "Кобзар"], address: { city: "Одеса", zip: 65000 }, status: "active" },
  { username: "dmytro", email: "dmytro@i.ua", borrowed_books: ["Захар Беркут"], address: { city: "Харків", zip: 61000 }, status: "suspended" },
  { username: "olena", email: "olena@i.ua", borrowed_books: [], address: { city: "Дніпро", zip: 49000 }, status: "active" },
  { username: "viktor", email: "viktor@i.ua", borrowed_books: ["Каменярі", "Маруся"], address: { city: "Вінниця", zip: 21000 }, status: "active" },
  { username: "yulia", email: "yulia@i.ua", borrowed_books: [], address: { city: "Запоріжжя", zip: 69000 }, status: "active" },
  { username: "andriy", email: "andriy@i.ua", borrowed_books: ["Intermezzo"], address: { city: "Чернівці", zip: 58000 }, status: "active" },
  { username: "kateryna", email: "kate@i.ua", borrowed_books: [], address: { city: "Тернопіль", zip: 46000 }, status: "suspended" }
]);
```
Результати вставки:
https://screenshots/02_insert_authors.png
https://screenshots/03_insert_books.png
https://screenshots/04_insert_users.png

Базові CRUD операції:

```javascript
// Пошук
db.books.find({ available: true, year: { $gt: 1900 } });
```
// Оновлення
```
db.books.updateOne({ title: "Кобзар" }, { $set: { available: false } });
db.books.updateMany({ year: { $lt: 1900 } }, { $set: { era: "Класика" } });
```
// Видалення (створення і видалення тимчасового запису)
```
db.books.insertOne({ title: "Тимчасова", temp: true });
db.books.deleteOne({ temp: true });
```
https://screenshots/05_crud.png

Створення індексів та перевірка продуктивності:

```javascript
// Створення трьох індексів
db.books.createIndex({ title: 1 });
db.books.createIndex({ author_id: 1, year: -1 });
db.authors.createIndex({ name: 1 }, { unique: true });
```
// Перевірка використання індексу
```
db.books.find({ title: "Кобзар" }).explain("executionStats");
```
https://screenshots/06_indexes.png
https://screenshots/07_collscan.png
https://screenshots/08_ixscan.png

3. Складні запити та агрегація (Рівень 2)
Складні запити з операторами:

```javascript
db.books.find({ $and: [ { available: true }, { year: { $gt: 1900 } } ] });
db.books.find({ $or: [ { author_id: 1 }, { author_id: 3 } ] });
db.books.find({ genres: { $in: ["поезія", "драма"] } });
db.books.find({ title: { $regex: "^К" } });
```
https://screenshots/09_complex_queries.png

Агрегаційний pipeline:

```javascript
db.books.aggregate([
  { $group: { 
      _id: "$author_id", 
      total_books: { $sum: 1 }, 
      avg_pages: { $avg: "$pages" } 
  } },
  { $sort: { total_books: -1 } } 
]);
```
https://screenshots/10_aggregation.png

Об'єднання колекцій $lookup та створення View:

```javascript
db.books.aggregate([
  {
    $lookup: {
      from: "authors",
      localField: "author_id",
      foreignField: "_id",
      as: "author_info"
    }
  },
  { $unwind: "$author_info" },
  { $project: { title: 1, "author_info.name": 1, year: 1, _id: 0 } }
]);
```
```
db.createView("available_books", "books", [
  { $match: { available: true } },
  { $project: { title: 1, year: 1, _id: 0 } }
]);
```
https://screenshots/11_lookup.png
https://screenshots/12_view.png

Текстовий пошук:

```javascript
db.books.createIndex({ title: "text", description: "text" }, { default_language: "none" });
db.books.find({ $text: { $search: "кохання" } });
```
https://screenshots/13_text_search.png

4. Валідація, TTL, версіонування та бекап (Рівень 3)
Валідація схеми (JSON Schema):

```javascript
db.runCommand({
  collMod: "books",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "year", "available"],
      properties: {
        year: { bsonType: "int", minimum: 1000, maximum: 2026 }
      }
    }
  }
});
```
https://screenshots/14_validation.png

TTL Індекс та Версіонування:

```javascript
db.sessions.insertOne({ user: "test_user", login_time: new Date() });
db.sessions.createIndex({ login_time: 1 }, { expireAfterSeconds: 3600 });

db.books.updateOne(
  { title: "Кобзар" },
  { $push: { history: { date: new Date(), action: "Книгу взяли читати", user: "ivan" } } }
);
```
https://screenshots/15_ttl_history.png

Резервне копіювання (у CMD):

```cmd
mongodump --db library --out C:\backup\library_backup
mongorestore --nsFrom="library.*" --nsTo="library_test.*" C:\backup\library_backup
```
https://screenshots/16_mongodump.png

**5. Порівняльний аналіз реляційного та документного підходів**
Аспект	Реляційна БД (SQL)	Документна БД (MongoDB)
Схема даних	Жорстка, таблиці з чіткими стовпцями.	Гнучка, документи можуть мати різні поля.
Зв'язки	Швидкі та ефективні завдяки нормалізації.	Реалізуються через $lookup, але можуть бути повільними.
Масштабування	Вертикальне (купити потужніший сервер).	Горизонтальне (додати більше серверів, шардинг).
Транзакції	Повна підтримка ACID.	Підтримує ACID, але налаштування складніше.
Швидкість читання	Залежить від кількості JOIN-запитів.	Дуже швидко, бо всі дані в одному документі.
### Висновок
Під час виконання роботи я навчився створювати колекції з різнорідними документами, виконувати CRUD-операції, будувати складні агрегаційні запити та об'єднувати колекції через $lookup. Окрему увагу приділено оптимізації запитів через індекси та забезпеченню цілісності даних через валідацію JSON Schema. MongoDB виявилася зручним інструментом для роботи з великими обсягами неструктурованих даних.
