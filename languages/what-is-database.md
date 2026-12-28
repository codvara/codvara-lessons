<!-- ما هي قواعد البيانات؟ ابنِ جدولك الأول واستعلم منه بنفسك — https://codvara.blogspot.com/2026/07/what-is-database.html -->

**make_db.py**
```python
<span class="k">import

db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
    id INTEGER PRIMARY KEY,
    name TEXT <span class="k">NOT
    grade INTEGER
)<span class="s">""
rows = [(<span class="s">"Sara"
cur.<span class="f">executemany
db.<span class="f">commit
<span class="k">print
```

**terminal**
```bash
sqlite3 school.db <span class="s">".schema students"
```

**read_db.py**
```python
<span class="k">import

db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
<span class="k">for
    <span class="k">print
```

**terminal**
```bash
sqlite3 school.db <span class="s">"SELECT name, grade FROM students ORDER BY grade DESC;"
```

**top.py**
```python
<span class="k">import

db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
<span class="k">print
```

**fix_grade.py**
```python
<span class="k">import
db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
db.<span class="f">commit
<span class="k">print
<span class="k">print
```

**avg.py**
```python
<span class="k">import
db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
<span class="k">print
```

**dup_id.py**
```python
<span class="k">import

db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
```

**bad_table.py**
```python
<span class="k">import

db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
```

**bad_column.py**
```python
<span class="k">import

db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
```

**books.py**
```python
<span class="k">import

db = sqlite3.<span class="f">connect
cur = db.<span class="f">cursor
cur.<span class="f">execute
cur.<span class="f">executemany
                [(<span class="s">"Book A"
db.<span class="f">commit
cur.<span class="f">execute
<span class="k">print
```
