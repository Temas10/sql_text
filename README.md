SQL
=
В файлах можно найти подробный конспект курса по SQL, а также примеры кода.

Основы создания таблиц
-
```
CREATE TABLE       -- создание новой таблицы

INT PRIMARY KEY    -- целочисленный первичный ключ

AUTO_INCREMENT     -- автоматическая генерация значений

VARCHAR(n)         -- строка переменной длины до n символов

DECIMAL(m,n)       -- число с m цифр, n знаков после запятой

DATE               -- тип данных для даты

INSERT INTO        -- вставка данных в таблицу

VALUES             -- значения для вставки

SELECT * FROM      -- выборка всех данных из таблицы
```

Выборка данных
-
```
SELECT             -- выборка данных из таблицы

AS                 -- присвоение псевдонима столбцу

FROM               -- указание таблицы для выборки

WHERE              -- условие отбора записей

AND / OR           -- логические операторы (И / ИЛИ)

NOT                -- логическое отрицание

BETWEEN            -- проверка вхождения в диапазон

IN                 -- проверка вхождения в список

ORDER BY           -- сортировка результатов

ASC / DESC         -- сортировка по возрастанию/убыванию

LIKE               -- поиск по шаблону

%                  -- любой символ (0 и более) в LIKE

_                  -- один любой символ в LIKE

IF()               -- условная функция

ROUND()            -- округление числа

ABS()              -- модуль числа
```

Групповые операции

```
DISTINCT           -- уникальные значения столбца

GROUP BY           -- группировка данных

SUM()              -- сумма значений в группе

COUNT()            -- количество записей в группе

MIN()              -- минимальное значение

MAX()              -- максимальное значение

AVG()              -- среднее значение

HAVING             -- условие для групп (после GROUP BY)
```
Работа со временем
-
```
LIMIT              -- ограничение количества выводимых строк

DATEDIFF()         -- разница между датами в днях

MONTH()            -- номер месяца из даты

MONTHNAME()        -- название месяца (англ.)

DAY()              -- день месяца из даты

YEAR()             -- год из даты

DATE_ADD()         -- прибавление интервала к дате

INTERVAL           -- интервал времени

RAND()             -- случайное число от 0 до 1

FLOOR()            -- округление вниз
```

Вложенные запросы
-
```
IN                 -- проверка наличия в подзапросе

NOT IN             -- отсутствие в подзапросе

ANY                -- сравнение с любым значением подзапроса

ALL                -- сравнение со всеми значениями подзапроса

> ANY              -- больше хотя бы одного

< ALL              -- меньше всех

EXISTS             -- проверка существования записей
```

Корректировка данных
-
```
UPDATE             -- обновление данных

SET                -- установка новых значений

UPDATE ... SET ... WHERE   -- обновление с условием

NULL               -- пустое значение

IS NULL            -- проверка на NULL

IS NOT NULL        -- проверка на не-NULL

DELETE FROM        -- удаление записей

DELETE FROM ... WHERE      -- удаление с условием

CREATE TABLE ... AS SELECT -- создание таблицы из запроса
```

Операторы и функции
-
```
=  <>  >  <  >=  <=  -- операторы сравнения

*  /  +  -           -- арифметические операторы

()                   -- изменение приоритета операций

COUNT(*)             -- подсчет всех записей включая NULL

COUNT(столбец)       -- подсчет не-NULL значений

FLOOR()              -- округление вниз

CEILING()            -- округление вверх

POWER()              -- возведение в степень

SQRT()               -- квадратный корень

ABS()                -- модуль числа
```

Порядок выполнения SQL запроса
-
```
1. FROM     -- выбор таблицы

2. WHERE    -- фильтрация строк

3. GROUP BY -- группировка

4. HAVING   -- фильтрация групп

5. SELECT   -- формирование результата

6. ORDER BY -- сортировка

7. LIMIT    -- ограничение вывода
```
Применим весь, изученный потенциал SQL:
=
```
-- ==========================================================
-- Большой демонстрационный SQL-скрипт
-- Показывает весь потенциал ключевых слов,
-- рассмотренных в предыдущих файлах.
-- ----------------------------------------------------------
-- Совместимость: MySQL (используется AUTO_INCREMENT, DATE и пр.)
-- ==========================================================

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 1: СОЗДАНИЕ ТАБЛИЦ (CREATE TABLE, PRIMARY KEY, AUTO_INCREMENT) |
-- +-------------------------------------------------------------------+

-- Таблица книг (из table_base.md, select_data.md)
DROP TABLE IF EXISTS book;
CREATE TABLE book (
    book_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(50),
    author VARCHAR(30),
    price DECIMAL(8,2),
    amount INT,
    buy INT DEFAULT 0                 -- дополнительное поле для примеров обновления
);

-- Таблица поставок (из request_data_correct.md)
DROP TABLE IF EXISTS supply;
CREATE TABLE supply (
    supply_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(50),
    author VARCHAR(30),
    price DECIMAL(8,2),
    amount INT
);

-- Таблица нарушений ПДД (из request_correct.md)
DROP TABLE IF EXISTS traffic_violation;
CREATE TABLE traffic_violation (
    violation_id INT PRIMARY KEY AUTO_INCREMENT,
    violation VARCHAR(50),
    sum_fine DECIMAL(8,2)
);

-- Таблица штрафов (fine) (из request_correct.md)
DROP TABLE IF EXISTS fine;
CREATE TABLE fine (
    fine_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30),
    number_plate VARCHAR(6),
    violation VARCHAR(50),
    sum_fine DECIMAL(8,2),
    date_violation DATE,
    date_payment DATE
);

-- Таблица платежей (payment) (из request_correct.md)
DROP TABLE IF EXISTS payment;
CREATE TABLE payment (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30),
    number_plate VARCHAR(6),
    violation VARCHAR(50),
    date_payment DATE
);

-- Таблица командировок (trip) (из select_request.md)
DROP TABLE IF EXISTS trip;
CREATE TABLE trip (
    trip_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30),
    city VARCHAR(25),
    per_diem DECIMAL(8,2),
    date_first DATE,
    date_last DATE
);

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 2: ВСТАВКА ДАННЫХ (INSERT INTO ... VALUES, INSERT SELECT)    |
-- +-------------------------------------------------------------------+

-- Заполнение таблицы book (данные из select_group.md с небольшими дополнениями)
INSERT INTO book (title, author, price, amount, buy) VALUES
('Мастер и Маргарита', 'Булгаков М.А.', 670.99, 3, 0),
('Белая гвардия', 'Булгаков М.А.', 540.50, 5, 3),
('Идиот', 'Достоевский Ф.М.', 460.00, 10, 8),
('Братья Карамазовы', 'Достоевский Ф.М.', 799.01, 3, 0),
('Игрок', 'Достоевский Ф.М.', 480.50, 10, 2),
('Стихотворения и поэмы', 'Есенин С.А.', 650.00, 15, 15),
('Евгений Онегин', 'Пушкин А.С.', 610.00, 2, 1);   -- добавили для разнообразия

-- Заполнение таблицы supply (из request_data_correct.md)
INSERT INTO supply (title, author, price, amount) VALUES
('Лирика', 'Пастернак Б.Л.', 518.99, 2),
('Черный человек', 'Есенин С.А.', 570.20, 6),
('Белая гвардия', 'Булгаков М.А.', 540.50, 7),
('Идиот', 'Достоевский Ф.М.', 360.80, 3),
('Стихотворения и поэмы', 'Есенин С.А.', 650.00, 10);   -- добавили дубликат

-- Заполнение таблицы traffic_violation (из request_correct.md)
INSERT INTO traffic_violation (violation, sum_fine) VALUES
('Превышение скорости(от 20 до 40)', 500.00),
('Превышение скорости(от 40 до 60)', 1000.00),
('Проезд на запрещающий сигнал', 1000.00);

-- Заполнение таблицы fine (из request_correct.md)
INSERT INTO fine (name, number_plate, violation, sum_fine, date_violation, date_payment) VALUES
('Баранов П.Е.', 'Р523ВТ', 'Превышение скорости(от 40 до 60)', NULL, '2020-02-14', NULL),
('Абрамова К.А.', 'О111АВ', 'Проезд на запрещающий сигнал', NULL, '2020-02-23', NULL),
('Яковлев Г.Р.', 'Т330ТТ', 'Проезд на запрещающий сигнал', NULL, '2020-03-03', NULL),
('Баранов П.Е.', 'Р523ВТ', 'Превышение скорости(от 40 до 60)', 500.00, '2020-01-12', '2020-01-17'),
('Абрамова К.А.', 'О111АВ', 'Проезд на запрещающий сигнал', 1000.00, '2020-01-14', '2020-02-27'),
('Яковлев Г.Р.', 'Т330ТТ', 'Превышение скорости(от 20 до 40)', 500.00, '2020-01-23', '2020-02-23'),
('Яковлев Г.Р.', 'М701АА', 'Превышение скорости(от 20 до 40)', NULL, '2020-01-12', NULL),
('Колесов С.П.', 'К892АХ', 'Превышение скорости(от 20 до 40)', NULL, '2020-02-01', NULL);

-- Заполнение таблицы payment (из request_correct.md)
INSERT INTO payment (name, number_plate, violation, date_payment) VALUES
('Яковлев Г.Р.', 'Т330ТТ', 'Проезд на запрещающий сигнал', '2020-03-22'),
('Абрамова К.А.', 'О111АВ', 'Проезд на запрещающий сигнал', '2020-03-15');

-- Заполнение таблицы trip (данные из select_request.md)
INSERT INTO trip (name, city, per_diem, date_first, date_last) VALUES
('Баранов П.Е.', 'Москва', 700.00, '2020-01-12', '2020-01-17'),
('Абрамова К.А.', 'Москва', 700.00, '2020-02-23', '2020-03-01'),
('Яковлев Г.Р.', 'Новосибирск', 450.00, '2020-03-03', '2020-03-12'),
('Абрамова К.А.', 'Владивосток', 450.00, '2020-07-02', '2020-07-13'),
('Федорова А.Ю.', 'Томск', 450.00, '2020-06-20', '2020-06-26'),
('Абрамова К.А.', 'Санкт-Петербург', 700.00, '2020-05-28', '2020-06-04'),
('Федорова А.Ю.', 'Новосибирск', 450.00, '2020-05-25', '2020-06-04'),
('Колесов С.П.', 'Новосибирск', 450.00, '2020-02-27', '2020-03-12'),
('Семенов И.В.', 'Санкт-Петербург', 700.00, '2020-06-01', '2020-06-03'),
('Ильиных Г.Р.', 'Владивосток', 450.00, '2020-01-14', '2020-02-05');

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 3: ПРОСТЫЕ SELECT С ФИЛЬТРАЦИЕЙ (WHERE, AND, OR, NOT, LIKE,...) |
-- +-------------------------------------------------------------------+

-- 3.1. Простая выборка всех столбцов (SELECT * FROM)
SELECT * FROM book;

-- 3.2. Выборка отдельных столбцов с псевдонимами (AS)
SELECT title AS Название, price AS Цена FROM book;

-- 3.3. Вычисляемый столбец (price * amount)
SELECT title, price, amount, price * amount AS total FROM book;

-- 3.4. WHERE с операторами сравнения
SELECT title, price FROM book WHERE price < 600;

-- 3.5. Логические операции (AND, OR)
SELECT title, author, price FROM book 
WHERE (author = 'Булгаков М.А.' OR author = 'Есенин С.А.') AND price > 600;

-- 3.6. BETWEEN
SELECT title, amount FROM book WHERE amount BETWEEN 5 AND 14;

-- 3.7. IN
SELECT title, price FROM book WHERE author IN ('Булгаков М.А.', 'Достоевский Ф.М.');

-- 3.8. LIKE (поиск по шаблону)
-- Фамилии, начинающиеся на 'А'
SELECT name FROM trip WHERE name LIKE 'А%';
-- Названия книг из двух слов (содержат пробел)
SELECT title FROM book WHERE title LIKE '% %';

-- 3.9. IS NULL / IS NOT NULL
SELECT name, violation, sum_fine FROM fine WHERE sum_fine IS NULL;
SELECT name, violation, sum_fine FROM fine WHERE date_payment IS NOT NULL;

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 4: ИСПОЛЬЗОВАНИЕ ФУНКЦИЙ (IF, ROUND, ABS, DATEDIFF, MONTH, ...) |
-- +-------------------------------------------------------------------+

-- 4.1. Логическая функция IF в вычисляемом столбце
SELECT title, amount, price,
    IF(amount < 4, 'мало', IF(amount < 11, 'средне', 'много')) AS категория
FROM book;

-- 4.2. IF в UPDATE (будет позже)

-- 4.3. Математические функции: ROUND, ABS
SELECT title, price, ROUND(price * 1.2, 0) AS price_with_tax FROM book;
SELECT title, amount, ABS(amount - 10) AS deviation_from_10 FROM book;

-- 4.4. Функции для работы с датами
-- DATEDIFF – длительность командировки в днях (включая первый и последний день)
SELECT name, city, date_first, date_last, 
       DATEDIFF(date_last, date_first) + 1 AS days
FROM trip;

-- MONTH, YEAR – выделение месяца и года
SELECT name, city, date_first FROM trip 
WHERE MONTH(date_first) = 2 AND YEAR(date_first) = 2020;

-- MONTHNAME – название месяца
SELECT MONTHNAME(date_first) AS month, COUNT(*) AS trips
FROM trip
GROUP BY month;

-- DATE_ADD – пример: дата окончания + 10 дней
SELECT name, date_last, DATE_ADD(date_last, INTERVAL 10 DAY) AS reminder_date
FROM trip;

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 5: ГРУППИРОВКА И АГРЕГАЦИЯ (GROUP BY, HAVING, SUM, COUNT, AVG, MIN, MAX) |
-- +-------------------------------------------------------------------+

-- 5.1. Простая группировка с COUNT и SUM
SELECT author, SUM(amount) AS total_books, COUNT(*) AS titles
FROM book
GROUP BY author;

-- 5.2. Группировка с несколькими столбцами (из request_correct.md)
SELECT name, number_plate, violation, COUNT(*) AS count
FROM fine
GROUP BY name, number_plate, violation;

-- 5.3. Агрегатные функции: MIN, MAX, AVG
SELECT author,
       MIN(price) AS min_price,
       MAX(price) AS max_price,
       ROUND(AVG(price), 2) AS avg_price
FROM book
GROUP BY author;

-- 5.4. HAVING – фильтр групп
SELECT author, SUM(amount) AS total_books
FROM book
GROUP BY author
HAVING total_books > 10;

-- 5.5. Агрегация по всей таблице (без GROUP BY)
SELECT SUM(amount) AS total_amount, SUM(price * amount) AS total_cost
FROM book;

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 6: СОРТИРОВКА (ORDER BY) И ОГРАНИЧЕНИЕ (LIMIT)            |
-- +-------------------------------------------------------------------+

-- 6.1. Сортировка по одному столбцу
SELECT title, price FROM book ORDER BY price DESC;

-- 6.2. Сортировка по нескольким столбцам
SELECT author, title, amount FROM book ORDER BY author, amount DESC;

-- 6.3. LIMIT – первые N записей
SELECT title, price FROM book ORDER BY price ASC LIMIT 3;

-- 6.4. Сочетание ORDER BY и LIMIT (самая ранняя командировка)
SELECT * FROM trip ORDER BY date_first LIMIT 1;

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 7: ВЛОЖЕННЫЕ ЗАПРОСЫ (SUBQUERIES)                         |
-- +-------------------------------------------------------------------+

-- 7.1. Скалярный подзапрос в WHERE
-- Книги дешевле средней цены
SELECT title, price FROM book
WHERE price < (SELECT AVG(price) FROM book);

-- 7.2. Подзапрос с IN
-- Авторы, у которых есть книги количеством больше 10
SELECT DISTINCT author FROM book
WHERE author IN (SELECT author FROM book WHERE amount > 10);

-- 7.3. Подзапрос с ANY
-- Книги, количество которых больше хотя бы одного среднего количества по авторам
SELECT title, amount FROM book
WHERE amount > ANY (SELECT AVG(amount) FROM book GROUP BY author);

-- 7.4. Подзапрос с ALL
-- Книги, количество которых меньше всех средних количеств по авторам
SELECT title, amount FROM book
WHERE amount < ALL (SELECT AVG(amount) FROM book GROUP BY author);

-- 7.5. Коррелированный подзапрос (пример: книги дороже средней цены своего автора)
SELECT title, author, price
FROM book b1
WHERE price > (SELECT AVG(price) FROM book b2 WHERE b2.author = b1.author);

-- 7.6. Подзапрос в SELECT (вывод среднего количества рядом с каждой книгой)
SELECT title, amount,
       (SELECT ROUND(AVG(amount), 2) FROM book) AS avg_amount
FROM book;

-- 7.7. Подзапрос в HAVING (авторы, у которых максимальная цена выше общей средней)
SELECT author, MAX(price) AS max_price
FROM book
GROUP BY author
HAVING MAX(price) > (SELECT AVG(price) FROM book);

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 8: ОБНОВЛЕНИЕ ДАННЫХ (UPDATE)                              |
-- +-------------------------------------------------------------------+

-- 8.1. Простое UPDATE с условием
-- Увеличить цену на 10% для книг Пушкина
UPDATE book SET price = price * 1.1 WHERE author = 'Пушкин А.С.';

-- 8.2. UPDATE с использованием IF
-- Для книг, у которых количество на складе меньше 5, установить buy = 0,
-- иначе уменьшить buy на 1, но не ниже 0.
UPDATE book
SET buy = IF(amount < 5, 0, GREATEST(buy - 1, 0))
WHERE amount > 0;

-- 8.3. UPDATE с использованием нескольких таблиц
-- Заполнить пустые суммы штрафов из таблицы traffic_violation
UPDATE fine f, traffic_violation tv
SET f.sum_fine = tv.sum_fine
WHERE f.violation = tv.violation AND f.sum_fine IS NULL;

-- 8.4. UPDATE с подзапросом
-- Увеличить в 2 раза сумму неоплаченных штрафов для тех, кто совершил одно и то же нарушение дважды
UPDATE fine
SET sum_fine = sum_fine * 2
WHERE date_payment IS NULL AND (name, number_plate, violation) IN (
    SELECT name, number_plate, violation
    FROM (SELECT name, number_plate, violation
          FROM fine
          GROUP BY name, number_plate, violation
          HAVING COUNT(*) >= 2) AS tmp
);

-- 8.5. UPDATE с датами (пример из request_correct.md с payment)
-- Обновить дату оплаты и уменьшить штраф вдвое, если оплачено в течение 20 дней
UPDATE fine f, payment p
SET f.sum_fine = IF(DATEDIFF(p.date_payment, f.date_violation) <= 20, f.sum_fine/2, f.sum_fine),
    f.date_payment = p.date_payment
WHERE f.date_payment IS NULL 
  AND (f.name, f.number_plate, f.violation) = (p.name, p.number_plate, p.violation);

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 9: УДАЛЕНИЕ ДАННЫХ (DELETE)                                |
-- +-------------------------------------------------------------------+

-- 9.1. Удаление по условию
-- Удалить из таблицы supply книги, которых нет в book (используем NOT IN)
DELETE FROM supply
WHERE title NOT IN (SELECT title FROM book);

-- 9.2. Удаление с подзапросом (более сложный пример)
-- Удалить из trip командировки сотрудников, которые ни разу не оплатили штраф
DELETE FROM trip
WHERE name IN (
    SELECT name FROM fine
    WHERE date_payment IS NULL
    GROUP BY name
    HAVING COUNT(*) >= 2
);

-- +-------------------------------------------------------------------+
-- | ЧАСТЬ 10: СОЗДАНИЕ ТАБЛИЦЫ ИЗ ЗАПРОСА (CREATE TABLE ... AS SELECT) |
-- +-------------------------------------------------------------------+

-- 10.1. Создать таблицу с неоплаченными штрафами
DROP TABLE IF EXISTS unpaid_fines;
CREATE TABLE unpaid_fines AS
SELECT name, number_plate, violation, sum_fine, date_violation
FROM fine
WHERE date_payment IS NULL;

-- 10.2. Создать таблицу с итогами по авторам (суммарная стоимость)
DROP TABLE IF EXISTS author_summary;
CREATE TABLE author_summary AS
SELECT author,
       COUNT(*) AS book_count,
       SUM(amount) AS total_copies,
       ROUND(AVG(price), 2) AS avg_price,
       SUM(price * amount) AS total_value
FROM book
GROUP BY author;

-- +-------------------------------------------------------------------+
-- | ЗАКЛЮЧИТЕЛЬНЫЙ ЗАПРОС: ВЫБОРКА ИЗ СОЗДАННЫХ ТАБЛИЦ ДЛЯ ПРОВЕРКИ  |
-- +-------------------------------------------------------------------+
SELECT 'Все созданные таблицы готовы. Пример: данные из author_summary' AS message;
SELECT * FROM author_summary;
SELECT * FROM unpaid_fines;

-- +-------------------------------------------------------------------+
-- | КОНЕЦ СКРИПТА                                                     |
-- +-------------------------------------------------------------------+
```
