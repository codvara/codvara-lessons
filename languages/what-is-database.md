<!-- ما هي قواعد البيانات؟ ابنِ جدولك الأول واستعلم منه بنفسك — https://codvara.blogspot.com/2026/07/what-is-database.html -->

**make_db.py**
```python
import

db = sqlite3.connect
cur = db.cursor
cur.execute
    id INTEGER PRIMARY KEY,
    name TEXT NOT
    grade INTEGER
)""
rows = [("Sara"
cur.executemany
db.commit
print
```

**terminal**
```bash
sqlite3 school.db ".schema students"
```

**read_db.py**
```python
import

db = sqlite3.connect
cur = db.cursor
for
    print
```

**terminal**
```bash
sqlite3 school.db "SELECT name, grade FROM students ORDER BY grade DESC;"
```

**top.py**
```python
import

db = sqlite3.connect
cur = db.cursor
cur.execute
print
```

**fix_grade.py**
```python
import
db = sqlite3.connect
cur = db.cursor
cur.execute
db.commit
print
print
```

**avg.py**
```python
import
db = sqlite3.connect
cur = db.cursor
cur.execute
print
```

**dup_id.py**
```python
import

db = sqlite3.connect
cur = db.cursor
cur.execute
```

**bad_table.py**
```python
import

db = sqlite3.connect
cur = db.cursor
cur.execute
```

**bad_column.py**
```python
import

db = sqlite3.connect
cur = db.cursor
cur.execute
```

**books.py**
```python
import

db = sqlite3.connect
cur = db.cursor
cur.execute
cur.executemany
                [("Book A"
db.commit
cur.execute
print
```
