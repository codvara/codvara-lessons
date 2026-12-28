<!-- الأنابيب وإعادة التوجيه: الخط العمودي وعلامات التوجيه (Pipes & Redirection) — https://codvara.blogspot.com/2026/12/shell-pipes-redirection.html -->

**bash**
```bash
ls *.md | wc -l
```

**bash**
```bash
ls -l | wc -l
```

**bash**
```bash
grep ERROR app.log | wc -l
```

**bash**
```bash
grep ERROR app.log | cut -d' ' -f1 | sort | uniq -c
```

**bash**
```bash
sort names.txt | uniq -c | sort -rn | head -3
```

**bash**
```bash
ls -l | grep txt | wc -l
```

**bash**
```bash
cut -d' ' -f2 app.log | sort -n | head -2
```

**bash**
```bash
echo "أول سطر في الملف" > notes.txt
cat notes.txt
```

**bash**
```bash
echo "سطر تانٍ" >> notes.txt
cat notes.txt
```

**bash**
```bash
ls *.md 2>/dev/null | wc -l
```

**bash**
```bash
ls *.md 2>&1 | tee err.txt
```

**bash**
```bash
grep ERROR app.log > errors.txt
wc -l < errors.txt
```
