<!-- كيف تقرأ توثيقًا (Documentation) وتجد الجواب بنفسك — https://codvara.blogspot.com/2026/12/read-documentation.html -->

**bash**
```bash
python3 -m pydoc str.split
```

**sig.py**
```python
import json
 
lines = json.dumps.__doc__.splitlines()
print(lines[0])
print(len(lines))
```

**bash**
```bash
python3 -c "import inspect, json; print(inspect.signature(json.dumps))"
```

**try1.py**
```python
name = "raad"
print(name.upper(1))
```

**bash**
```bash
python3 -c "print(str.upper.__doc__)"
```

**bash**
```bash
python3 --version
```

**bash**
```bash
python3 -c "import json; print(json.dumps({'a': 1, 'b': [2, 3]}, indent=2))"
```

**bash**
```bash
python3 -c "import json; print(json.dumps({'title': 'الطرفية'}, ensure_ascii=False))"
python3 -c "import json; print(json.dumps({'title': 'الطرفية'}))"
```
