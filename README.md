Звіт з лабораторної роботи № 3Тема: Модифікація даних та транзакціїВиконав: Рябець Віктор ПавловичГрупа: ІПЗ-23Варіант: Система управління бібліотекоюСУБД: PostgreSQL (Supabase)Мета роботиЗдобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій (ACID) для забезпечення цілісності даних, навчитися працювати з обмеженнями цілісності, каскадними операціями, тригерами аудиту, версіонуванням та точками збереження.Рівень 1. Базові операції модифікаціїКрок 1. Створення структури бази данихСтворено 4 основні таблиці (authors, books, readers, lendings) з обмеженнями PRIMARY KEY, NOT NULL, UNIQUE, CHECK та FOREIGN KEY ... ON DELETE RESTRICT.SQLCREATE TABLE authors (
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

CREATE TABLE readers (
    reader_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Blocked', 'Inactive'))
);

CREATE TABLE lendings (
    lending_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    return_date DATE,
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE RESTRICT,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE RESTRICT,
    CHECK (due_date > lending_date),
    CHECK (return_date IS NULL OR return_date >= lending_date)
);
Крок 2. Додавання тестових данихЗаповнено таблиці authors (5 записів), books (5 записів) та readers (4 записи).Крок 3. Безпечне оновлення записівВиконано оновлення кількості доступних примірників для книги book_id = 1 («Кобзар») з умовою available_copies > 0 (8 → 7).Скріншот: screenshots/l3_02.png.   SQLUPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;

SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1;
Крок 4. Операції з транзакціямиВидачу книги оформлено в межах атомарної транзакції BEGIN ... COMMIT (результат для «Кобзаря»: 6).Скріншот: screenshots/l3_03.png.   SQLBEGIN;
INSERT INTO lendings (book_id, reader_id, due_date)
VALUES (1, 1, CURRENT_DATE + INTERVAL '14 days');

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;

SELECT * FROM lendings WHERE lending_id = LASTVAL();
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;
COMMIT;
Крок 5. Демонстрація ROLLBACKСпроба видалити автора з книгами (author_id = 1) порушила обмеження ON DELETE RESTRICT. Після ROLLBACK запис «Тарас Шевченко» залишився в таблиці authors.Скріншот: screenshots/l3_04_rollback.png.   Крок 6. Безпечне видаленняВидалення читача зі статусом Inactive виконано після перевірки відсутності активних видач (return_date IS NULL).Рівень 2. Розширена функціональністьКрок 1. Таблиці reservations та audit_logСтворено таблицю бронювань з ON DELETE CASCADE та таблицю аудиту з полями old_data / new_data типу JSONB.Скріншот: screenshots/l3_05_audit_setup.png.   SQLCREATE TABLE IF NOT EXISTS reservations (
    reservation_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expiration_date TIMESTAMP NOT NULL,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Fulfilled', 'Cancelled', 'Expired')),
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE CASCADE,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    record_id INTEGER NOT NULL,
    old_data JSONB,
    new_data JSONB,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    changed_by VARCHAR(100) DEFAULT CURRENT_USER
);
Крок 2. Складні транзакції (повернення книги)В одній транзакції об'єднано оновлення return_date у lendings, збільшення available_copies у books і переведення активного бронювання у статус Fulfilled.Крок 3. Використання SAVEPOINTПродемонстровано частковий відкат через SAVEPOINT after_author та ROLLBACK TO SAVEPOINT after_author при додаванні авторки Ольги Кобилянської та книги «Земля».Скріншот: screenshots/l3_06_savepoint.png.   Крок 4. Каскадні операції та тригер аудитуПідтверджено відсутність «осиротілих» бронювань після видалення «Тестової книги» (book_id = 8). У audit_log зафіксовано послідовність INSERT, DELETE та UPDATE для «Кобзаря».Скріншоти: screenshots/l3_07_audit_log.png, screenshots/l3_08_cascade_and_lock.png.   Крок 5. Блокування записів (FOR UPDATE)Використано SELECT ... FOR UPDATE у транзакціях для запобігання втраті оновлень (lost update) при паралельному доступі.Рівень 3. Творче розширенняКрок 1. Система версіонування (books_versions)Створено таблицю books_versions, функцію create_book_version() та тригер book_versioning_trigger для автоматичного збереження версій записів у форматі JSONB.Скріншот: screenshots/l3_09_books_versions.png.   SQLCREATE TABLE IF NOT EXISTS books_versions (
    version_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    version_number INTEGER NOT NULL,
    data JSONB NOT NULL,
    valid_from TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    valid_to TIMESTAMP,
    created_by VARCHAR(100) DEFAULT CURRENT_USER,
    UNIQUE(book_id, version_number)
);

CREATE OR REPLACE FUNCTION create_book_version()
RETURNS TRIGGER AS $$
DECLARE
    v_version_number INTEGER;
BEGIN
    UPDATE books_versions
    SET valid_to = CURRENT_TIMESTAMP
    WHERE book_id = NEW.book_id AND valid_to IS NULL;

    SELECT COALESCE(MAX(version_number), 0) + 1
    INTO v_version_number
    FROM books_versions
    WHERE book_id = NEW.book_id;

    INSERT INTO books_versions (book_id, version_number, data)
    VALUES (NEW.book_id, v_version_number, row_to_json(NEW)::jsonb);

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS book_versioning_trigger ON books;

CREATE TRIGGER book_versioning_trigger
AFTER INSERT OR UPDATE ON books
FOR EACH ROW
EXECUTE FUNCTION create_book_version();
Крок 2. Точки бекапу (backup_points)Створено таблицю backup_points і функцію create_backup_point(p_name, p_description) для збереження JSONB-знімків стану таблиць books, authors, readers та lendings.Скріншот: screenshots/l3_12_backup_func.png.   SQLCREATE TABLE IF NOT EXISTS backup_points (
    backup_id SERIAL PRIMARY KEY,
    backup_name VARCHAR(100) NOT NULL,
    backup_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    description TEXT,
    data_snapshot JSONB
);

CREATE OR REPLACE FUNCTION create_backup_point(p_name VARCHAR, p_description TEXT DEFAULT NULL)
RETURNS INTEGER AS $$
DECLARE
    v_backup_id INTEGER;
    v_snapshot JSONB;
BEGIN
    SELECT jsonb_build_object(
        'books', (SELECT jsonb_agg(row_to_json(b)) FROM books b),
        'authors', (SELECT jsonb_agg(row_to_json(a)) FROM authors a),
        'readers', (SELECT jsonb_agg(row_to_json(r)) FROM readers r),
        'lendings', (SELECT jsonb_agg(row_to_json(l)) FROM lendings l)
    ) INTO v_snapshot;

    INSERT INTO backup_points (backup_name, description, data_snapshot)
    VALUES (p_name, p_description, v_snapshot)
    RETURNING backup_id INTO v_backup_id;

    RETURN v_backup_id;
END;
$$ LANGUAGE plpgsql;
Крок 3. Представлення історії змін (books_change_history)Створено представлення з коректним оператором ->> для отримання текстових полів із JSONB. Вибірка повернула 4 рядки з описами операцій (Додано нову книгу, Видалено книгу, Оновлено: Доступні примірники: 6 -> 5).Скріншот: screenshots/l3_11_books_change_history.png.   SQLCREATE OR REPLACE VIEW books_change_history AS
SELECT
    a.log_id,
    a.operation,
    a.record_id AS book_id,
    COALESCE(a.new_data->>'title', a.old_data->>'title') AS title,
    CASE
        WHEN a.operation = 'INSERT' THEN 'Додано нову книгу'
        WHEN a.operation = 'UPDATE' THEN
            'Оновлено: ' ||
            CASE
                WHEN COALESCE(a.old_data->>'available_copies', '') <> COALESCE(a.new_data->>'available_copies', '')
                THEN 'Доступні примірники: ' || COALESCE(a.old_data->>'available_copies', '?') || ' -> ' || COALESCE(a.new_data->>'available_copies', '?')
                ELSE 'Інші поля'
            END
        WHEN a.operation = 'DELETE' THEN 'Видалено книгу'
    END AS change_description,
    a.changed_at,
    a.changed_by
FROM audit_log a
WHERE a.table_name = 'books'
ORDER BY a.changed_at DESC;
ВисновкиСтворено реляційну базу даних системи управління бібліотекою з обмеженнями цілісності (PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK).Опановано безпечні операції модифікації даних (INSERT, UPDATE, DELETE) з перевіркою умов WHERE.Підтверджено атомарність транзакцій (BEGIN, COMMIT, ROLLBACK) та можливість часткового відкату через SAVEPOINT.Перевірено каскадне видалення (ON DELETE CASCADE) для бронювань і захист авторів через ON DELETE RESTRICT.Впроваджено автоматичний аудит змін у audit_log, версіонування у books_versions, знімки стану в backup_points та аналітичне представлення books_change_history.Додаток А. Скріншоти виконанняФайлОпис результатуl3_02.pngБезпечний UPDATE для книги «Кобзар» (available_copies: 7)l3_03.pngТранзакція видачі книги BEGIN ... COMMIT (available_copies: 6)l3_04_rollback.pngROLLBACK та збереження автора author_id = 1 (Тарас Шевченко)l3_05_audit_setup.pngСтворення таблиць reservations та audit_logl3_06_savepoint.pngТранзакція з SAVEPOINT для книги «Земля»l3_07_audit_log.pngПеревірка зв'язку з автором та запису в audit_logl3_08_cascade_and_lock.pngВідсутність осиротілих бронювань та хронологія в audit_logl3_09_books_versions.pngСтворення таблиці books_versions та функції create_book_version()l3_11_books_change_history.pngСтворення представлення books_change_history (з ->>)l3_12_backup_func.pngСтворення таблиці backup_points та функції create_backup_point()     
