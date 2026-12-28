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
    name TEXT <span class="k">NOT
    score INTEGER
);

<span class="k">INSERT
    (<span class="s">'رائد'
    (<span class="s">'سارة'
    (<span class="s">'عمر'
    (<span class="s">'ليلى'
```

**select_all.sql**
```sql
<span class="k">SELECT
```

**filter_score.sql**
```sql
<span class="k">SELECT
```

**order_score.sql**
```sql
<span class="k">SELECT
```

**aggregates.sql**
```sql
SELECT COUNT(*) AS total, AVG(score) AS average, MAX(score) AS top
FROM students;
```

**update_score.sql**
```sql
<span class="k">UPDATE
```

**check_update.sql**
```sql
<span class="k">SELECT
<span class="k">UPDATE
```

**delete_student.sql**
```sql
<span class="k">DELETE
```

**courses.sql**
```sql
CREATE TABLE courses (
    id INTEGER PRIMARY KEY,
    title TEXT,
    student_id INTEGER
);

<span class="k">INSERT
    (<span class="s">'بايثون'
    (<span class="s">'جافاسكربت'
    (<span class="s">'بايثون'
```

**join_students.sql**
```sql
<span class="k">SELECT
<span class="k">FROM
<span class="k">JOIN
```

**join_types.sql**
```sql
<span class="k">SELECT
<span class="k">FROM
LEFT <span class="k">JOIN
```

**count_course.sql**
```sql
<span class="k">SELECT
<span class="k">FROM
<span class="k">GROUP
```

**joins.sql**
```sql
<span class="k">SELECT
<span class="k">FROM
LEFT <span class="k">JOIN
<span class="k">WHERE
```

**report_long.sql**
```sql
<span class="k">SELECT
<span class="k">FROM
<span class="k">JOIN
<span class="k">WHERE
<span class="k">GROUP
<span class="k">HAVING
<span class="k">ORDER
<span class="k">LIMIT
```

**null_test.sql**
```sql
<span class="k">SELECT
<span class="k">SELECT
```

**report.sql**
```sql
<span class="k">SELECT
    name,
    score,
    CASE WHEN score >= <span class="n">60
<span class="k">FROM
<span class="k">ORDER
```

**report_case.sql**
```sql
<span class="k">SELECT
    <span class="f">COUNT
    <span class="f">SUM
    <span class="f">ROUND
<span class="k">FROM
```

**ans1.sql**
```sql
<span class="k">SELECT
<span class="k">WHERE
<span class="k">ORDER
```

**ans2.sql**
```sql
<span class="k">SELECT
<span class="k">FROM
<span class="k">GROUP
```

**ans3.sql**
```sql
<span class="k">SELECT
<span class="k">FROM
<span class="k">GROUP
<span class="k">ORDER
```

**explain.sql**
```sql
EXPLAIN QUERY PLAN <span class="k">SELECT
```

**index.sql**
```sql
CREATE INDEX idx_score <span class="k">ON
EXPLAIN QUERY PLAN <span class="k">SELECT
```

**export.sh**
```bash
.mode csv
.output students.csv
<span class="k">SELECT
.output stdout
```

**backup.sh**
```bash
.backup backup.db
```

**report.py**
```python
<span class="k">import

conn = sqlite3.<span class="f">connect
rows = conn.<span class="f">execute
<span class="k">print
conn.<span class="f">close
```
