<!-- تعلم SQL من الصفر: من SELECT إلى JOIN على جدول حقيقي — https://codvara.blogspot.com/2026/07/learn-sql-for-beginners.html -->

**check.sh**
```bash
sqlite3 --version
```

**open.sh**
```bash
sqlite3 practice.db
```

**mode.sql**
```sql
.mode box
```

**students.sql**
```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name TEXT NOT
    score INTEGER
);

INSERT
    ('رائد'
    ('سارة'
    ('عمر'
    ('ليلى'
```

**select_all.sql**
```sql
SELECT
```

**filter_score.sql**
```sql
SELECT
```

**order_score.sql**
```sql
SELECT
```

**aggregates.sql**
```sql
SELECT COUNT(*) AS total, AVG(score) AS average, MAX(score) AS top
FROM students;
```

**update_score.sql**
```sql
UPDATE
```

**check_update.sql**
```sql
SELECT
UPDATE
```

**delete_student.sql**
```sql
DELETE
```

**courses.sql**
```sql
CREATE TABLE courses (
    id INTEGER PRIMARY KEY,
    title TEXT,
    student_id INTEGER
);

INSERT
    ('بايثون'
    ('جافاسكربت'
    ('بايثون'
```

**join_students.sql**
```sql
SELECT
FROM
JOIN
```

**join_types.sql**
```sql
SELECT
FROM
LEFT JOIN
```

**count_course.sql**
```sql
SELECT
FROM
GROUP
```

**joins.sql**
```sql
SELECT
FROM
LEFT JOIN
WHERE
```

**report_long.sql**
```sql
SELECT
FROM
JOIN
WHERE
GROUP
HAVING
ORDER
LIMIT
```

**null_test.sql**
```sql
SELECT
SELECT
```

**report.sql**
```sql
SELECT
    name,
    score,
    CASE WHEN score >= 60
FROM
ORDER
```

**report_case.sql**
```sql
SELECT
    COUNT
    SUM
    ROUND
FROM
```

**ans1.sql**
```sql
SELECT
WHERE
ORDER
```

**ans2.sql**
```sql
SELECT
FROM
GROUP
```

**ans3.sql**
```sql
SELECT
FROM
GROUP
ORDER
```

**explain.sql**
```sql
EXPLAIN QUERY PLAN SELECT
```

**index.sql**
```sql
CREATE INDEX idx_score ON
EXPLAIN QUERY PLAN SELECT
```

**export.sh**
```bash
.mode csv
.output students.csv
SELECT
.output stdout
```

**backup.sh**
```bash
.backup backup.db
```

**report.py**
```python
import

conn = sqlite3.connect
rows = conn.execute
print
conn.close
```
