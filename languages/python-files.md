<!-- Python: اقرأ ملفًا واكتب آخر بلا مفاجآت — https://codvara.blogspot.com/2026/12/python-files.html -->

**notes.txt**
```text
سطر أول
سطر ثانٍ
سطر ثالث
```

**read.py**
```python
from pathlib import Path
 
p = Path("notes.txt")
text = p.read_text(encoding="utf-8")
lines = text.splitlines()
print("عدد الأسطر:", len(lines))
print("أول سطر:", lines[0])
print("عدد الحروف:", len(text))
 
out = Path("summary.txt")
out.write_text("عدد الأسطر: %d\n" % len(lines), encoding="utf-8")
print("كتبنا:", out.name, out.stat().st_size, "بايت")
 
try:
    Path("missing.txt").read_text(encoding="utf-8")
except FileNotFoundError as e:
    print("خطأ متوقع:", type(e).__name__)
```

**bash**
```bash
python3 -c "import os; s=open('notes.txt', encoding='utf-8').read(); print('chars', len(s), 'bytes', os.stat('notes.txt').st_size)"
```

**bash**
```bash
python3 -c "import sys; print('default:', sys.getdefaultencoding(), sys.getfilesystemencoding())"
```

**bash**
```bash
python3 -c "
try:
    open('notes.txt', encoding='ascii').read()
except UnicodeDecodeError as e:
    print(type(e).__name__, '->', str(e)[:80])
"
```

**bash**
```bash
python3 -c "
from pathlib import Path
lines = Path('notes.txt').read_text(encoding='utf-8').splitlines()
empty = [n for n in lines if n.strip() == '']
print('عدد الأسطر الفارغة:', len(empty))
"
```
