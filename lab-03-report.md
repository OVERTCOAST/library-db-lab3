# Лабораторна робота № 3. Модифікація даних та транзакції

- **Виконав:** Рябець Віктор Павлович
- **Група:** ІПЗ-33
- **Варіант:** Система управління бібліотекою
- **СУБД:** PostgreSQL (Supabase)

## Мета роботи
Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій (ACID), обмеження цілісності, каскадні операції, тригери аудиту, версіонування та точки збереження.

## Рівень 1. Базові операції модифікації

### Крок 1. Структура таблиць
```sql
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    birth_year INTEGER CHECK (birth_year >= 1000 AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)),
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    isbn VARCHAR(17) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL,
    publication_year INTEGER CHECK (publication_year >= 1450),
    genre VARCHAR(50),
    total_copies INTEGER DEFAULT 1 CHECK (total_copies >= 0),
    available_copies INTEGER DEFAULT 1 CHECK (available_copies >= 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES authors(author_id) ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
);
Безпечний UPDATE для «Кобзаря» (available_copies: 8 -> 7) — l3_02.png

Транзакція видачі BEGIN ... COMMIT (available_copies: 6) — l3_03.png

ROLLBACK при спробі видалити автора з книгами — l3_04_rollback.png

Рівень 2. Розширена функціональність
Таблиці reservations (ON DELETE CASCADE) та audit_log (JSONB) — l3_05_audit_setup.png

Частковий відкат через SAVEPOINT — l3_06_savepoint.png

Перевірка зв'язків, каскадного видалення та журналу аудиту — l3_07_audit_log.png, l3_08_cascade_and_lock.png

Рівень 3. Творче розширення
Таблиця books_versions і функція create_book_version() — l3_09_books_versions.png

Представлення books_change_history (оператор ->>) — l3_11_books_change_history.png

Таблиця backup_points і функція create_backup_point() — l3_12_backup_func.png

Висновки
Підтверджено роботу обмежень цілісності, атомарність транзакцій, відкат через SAVEPOINT, каскадне видалення, аудит у audit_log, версіонування та знімки стану.
