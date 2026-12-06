# Лабораторна робота 5. Керування БД, оптимізація продуктивності та автоматизація

## Загальна інформація

**Здобувач освіти:** Морозюк Микола Вікторович  
**Група:** ІПЗ-32  
**Обраний рівень складності:** 2

## Виконання завдань


### Рівень 1


### 1. Аналіз продуктивності: EXPLAIN ANALYZE

#### 1. Запит 1 (клієнти та сума замовлень): план до оптимізації

```sql
EXPLAIN ANALYZE SELECT c.contact_name, SUM(oi.quantity*oi.unit_price) AS total FROM customers c JOIN orders o ON o.customer_id=c.customer_id JOIN order_items oi ON oi.order_id=o.order_id GROUP BY c.contact_name ORDER BY total DESC;
```

Пояснення: Hash Join за трьома таблицями та сортування; на малому обсязі даних виконується за частки мілісекунди.

![Результат запиту 1](q01.png)

#### 2. Запит 2 (дорогі активні товари): план до оптимізації

```sql
EXPLAIN ANALYZE SELECT p.product_name FROM products p WHERE p.unit_price > 20000 AND p.discontinued = false ORDER BY p.unit_price;
```

![Результат запиту 2](q02.png)

#### 3. Запит 3 (доставлені замовлення з березня): план до оптимізації

```sql
EXPLAIN ANALYZE SELECT order_id, order_date, order_status FROM orders WHERE order_status='delivered' AND order_date >= '2024-03-01' ORDER BY order_date;
```

![Результат запиту 3](q03.png)


### 2. Індекси для оптимізації

#### 4. Створення трьох індексів

```sql
CREATE INDEX idx05_products_price_active ON products(unit_price) WHERE discontinued = false;
CREATE INDEX idx05_orders_status_date ON orders(order_status, order_date);
CREATE INDEX idx05_order_items_order_product ON order_items(order_id, product_id);
ANALYZE;
SELECT indexname, tablename FROM pg_indexes WHERE indexname LIKE 'idx05%';
```

![Результат запиту 4](q04.png)

#### 5. Запит 3 після індексації (SET enable_seqscan=off для демонстрації)

```sql
SET enable_seqscan = off;
EXPLAIN ANALYZE SELECT order_id, order_date, order_status FROM orders WHERE order_status='delivered' AND order_date >= '2024-03-01' ORDER BY order_date;
```

Пояснення: Таблиця містить лише десятки рядків, тому за замовчуванням планувальник вибирає Seq Scan; з вимкненим seqscan видно, що індекс застосовується. На великих таблицях індекс прискорить запит у рази.

![Результат запиту 5](q05.png)

#### 6. Запит 2 після індексації

```sql
SET enable_seqscan = off;
EXPLAIN ANALYZE SELECT p.product_name FROM products p WHERE p.unit_price > 20000 AND p.discontinued = false ORDER BY p.unit_price;
```

![Результат запиту 6](q06.png)


### 3. Представлення (VIEW)

#### 7. Два представлення

```sql
CREATE VIEW v_order_details AS
SELECT o.order_id, o.order_date, c.contact_name AS customer, p.product_name, oi.quantity,
       ROUND(oi.quantity*oi.unit_price*(1-oi.discount),2) AS line_total, o.order_status
FROM orders o JOIN customers c USING(customer_id) JOIN order_items oi USING(order_id) JOIN products p USING(product_id);
CREATE VIEW v_category_stats AS
SELECT cat.category_name, COUNT(p.product_id) AS products, ROUND(AVG(p.unit_price),2) AS avg_price
FROM categories cat LEFT JOIN products p USING(category_id) GROUP BY cat.category_name;
SELECT * FROM v_category_stats ORDER BY products DESC;
SELECT * FROM v_order_details LIMIT 5;
```

![Результат запиту 7](q07.png)


### 4. Тригер логування

#### 8. Таблиця логів і тригер на products

```sql
CREATE TABLE products_log (log_id SERIAL PRIMARY KEY, product_id INT, action TEXT, logged_at TIMESTAMP DEFAULT now(), details TEXT);
CREATE OR REPLACE FUNCTION trg_products_log() RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO products_log(product_id, action, details) VALUES (NEW.product_id, TG_OP, NEW.product_name || ' / ' || NEW.unit_price);
  RETURN NEW;
END; $$ LANGUAGE plpgsql;
CREATE TRIGGER trg_products_log AFTER INSERT OR UPDATE ON products FOR EACH ROW EXECUTE FUNCTION trg_products_log();
UPDATE products SET unit_price = unit_price + 100 WHERE product_id = 21;
INSERT INTO products (product_name, supplier_id, category_id, unit_price, units_in_stock) VALUES ('Тестовий товар', 1, 8, 999, 10);
SELECT * FROM products_log;
```

![Результат запиту 8](q08.png)


### 5. Користувач з обмеженими правами

#### 9. Роль analyst лише з правом читання окремих таблиць

```sql
CREATE ROLE analyst LOGIN PASSWORD 'analyst_pwd';
GRANT SELECT ON products, categories, v_category_stats TO analyst;
SET ROLE analyst;
SELECT COUNT(*) FROM products;
SELECT * FROM customers LIMIT 1;
UPDATE products SET unit_price = 1;
RESET ROLE;
```

Пояснення: Читання дозволених таблиць працює; доступ до customers і зміна даних відхиляються (permission denied).

![Результат запиту 9](q09.png)


### Рівень 2

#### 10. Складне представлення, що оновлюється через RULE

```sql
CREATE VIEW v_products_info AS
SELECT p.product_id, p.product_name, c.category_name, p.unit_price FROM products p JOIN categories c USING(category_id);
CREATE RULE r_products_info_upd AS ON UPDATE TO v_products_info DO INSTEAD
  UPDATE products SET product_name = NEW.product_name, unit_price = NEW.unit_price WHERE product_id = OLD.product_id;
UPDATE v_products_info SET unit_price = 750 WHERE product_id = 21;
SELECT * FROM v_products_info WHERE product_id = 21;
```

Пояснення: Правило перенаправляє UPDATE по складному представленню у базову таблицю.

![Результат запиту 10](q10.png)

#### 11. Тригер валідації: відхилення некоректних значень

```sql
CREATE OR REPLACE FUNCTION validate_product() RETURNS TRIGGER AS $$
BEGIN
  IF NEW.unit_price <= 0 THEN RAISE EXCEPTION 'Ціна має бути додатною: %', NEW.unit_price; END IF;
  IF length(trim(NEW.product_name)) < 3 THEN RAISE EXCEPTION 'Назва товару закоротка'; END IF;
  RETURN NEW;
END; $$ LANGUAGE plpgsql;
CREATE TRIGGER trg_validate_product BEFORE INSERT OR UPDATE ON products FOR EACH ROW EXECUTE FUNCTION validate_product();
INSERT INTO products (product_name, supplier_id, category_id, unit_price) VALUES ('Ok товар', 1, 8, -5);
INSERT INTO products (product_name, supplier_id, category_id, unit_price) VALUES ('X', 1, 8, 100);
INSERT INTO products (product_name, supplier_id, category_id, unit_price) VALUES ('Коректний товар', 1, 8, 100);
```

![Результат запиту 11](q11.png)

#### 12. Система аудиту: таблиця audit_log і універсальний тригер

```sql
CREATE TABLE audit_log (
  audit_id SERIAL PRIMARY KEY, operation VARCHAR(10) NOT NULL, table_name TEXT NOT NULL,
  changed_at TIMESTAMP DEFAULT now(), changed_by TEXT DEFAULT current_user, old_values JSONB, new_values JSONB);
CREATE OR REPLACE FUNCTION audit_trigger() RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP='INSERT' THEN INSERT INTO audit_log(operation,table_name,new_values) VALUES ('INSERT',TG_TABLE_NAME,to_jsonb(NEW)); RETURN NEW;
  ELSIF TG_OP='UPDATE' THEN INSERT INTO audit_log(operation,table_name,old_values,new_values) VALUES ('UPDATE',TG_TABLE_NAME,to_jsonb(OLD),to_jsonb(NEW)); RETURN NEW;
  ELSE INSERT INTO audit_log(operation,table_name,old_values) VALUES ('DELETE',TG_TABLE_NAME,to_jsonb(OLD)); RETURN OLD; END IF;
END; $$ LANGUAGE plpgsql;
CREATE TRIGGER trg_audit_customers AFTER INSERT OR UPDATE OR DELETE ON customers FOR EACH ROW EXECUTE FUNCTION audit_trigger();
UPDATE customers SET city = 'Київ' WHERE customer_id = 2;
INSERT INTO customers (contact_name, email) VALUES ('Тест Аудит', 'audit@test.ua');
DELETE FROM customers WHERE email = 'audit@test.ua';
SELECT audit_id, operation, table_name, changed_by, old_values->>'city' AS old_city, new_values->>'city' AS new_city FROM audit_log ORDER BY audit_id;
```

![Результат запиту 12](q12.png)

#### 13. Частковий індекс

```sql
CREATE INDEX idx05_orders_pending ON orders(order_date) WHERE order_status IN ('pending','processing');
ANALYZE orders;
SET enable_seqscan = off;
EXPLAIN SELECT order_id FROM orders WHERE order_status='pending' AND order_date > '2024-01-01';
```

Пояснення: Індекс містить лише незавершені замовлення, тому він малий і швидкий.

![Результат запиту 13](q13.png)

#### 14. Резервне копіювання pg_dump

```sql
\! pg_dump -h /tmp/pg -p 5433 -U postgres -d tm05 -f /tmp/backup_tm05.sql && ls -la /tmp/backup_tm05.sql && head -12 /tmp/backup_tm05.sql
```

![Результат запиту 14](q14.png)

#### 15. Відновлення з резервної копії

```sql
\! psql -h /tmp/pg -p 5433 -U postgres -c "DROP DATABASE IF EXISTS tm05_restore" -c "CREATE DATABASE tm05_restore" >/dev/null && psql -h /tmp/pg -p 5433 -U postgres -d tm05_restore -q -f /tmp/backup_tm05.sql 2>&1 | grep -c ERROR; psql -h /tmp/pg -p 5433 -U postgres -d tm05_restore -c "SELECT (SELECT count(*) FROM products) AS products, (SELECT count(*) FROM customers) AS customers, (SELECT count(*) FROM audit_log) AS audit_rows"
```

Пояснення: Кількість рядків у відновленій базі збігається з оригіналом.

![Результат запиту 15](q15.png)


## Висновки

Проаналізовано плани виконання запитів, створено індекси (у т.ч. частковий), представлення з RULE, тригери логування/валідації, аудит змін у audit_log, роль з обмеженими правами та виконано резервне копіювання й відновлення БД pg_dump.

**Самооцінка**: 4

**Обґрунтування**: виконано рівні 1 і 2; рівень 3 не виконувався.
