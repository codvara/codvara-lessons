<!-- find: ابحث عن الملفات لا عن النص — https://codvara.blogspot.com/2026/12/find.html -->

**bash**
```bash
find . -type f
```

**bash**
```bash
find . -name '*.py'
find src -name '*.py'
```

**bash**
```bash
find . -name '*.py' -not -path './build/*'
```

**bash**
```bash
find . -type f -newermt '2026-12-15'
find . -type f -size -10c
```

**bash**
```bash
find . -name '*.py' | wc -l
```

**bash**
```bash
find . -name '*.py' -not -path './build/*' -print0 | xargs -0 wc -l
```

**bash**
```bash
find . -type f -newermt '2026-12-20' -print0 | xargs -0 ls -l
```
