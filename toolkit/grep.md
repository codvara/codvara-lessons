<!-- grep: ابحث في ملفاتك بدل أن تفتحها — https://codvara.blogspot.com/2026/12/grep.html -->

**logs/app.log**
```text
2026-12-01 INFO  server started on port 3000
2026-12-01 ERROR db timeout after 5000ms
2026-12-02 INFO  server started on port 3000
2026-12-02 WARN  slow query 1200ms
2026-12-03 ERROR db timeout after 5000ms
```

**bash**
```bash
grep ERROR logs/app.log
```

**bash**
```bash
grep -c ERROR logs/app.log
grep -n WARN logs/app.log
grep -v INFO logs/app.log
grep -in error logs/app.log
```

**bash**
```bash
grep -rn 'port 3000' logs
grep -rl 'disk full' logs
```

**bash**
```bash
grep -E 'ERROR|WARN' logs/app.log
grep -o 'port [0-9]*' logs/app.log
```

**bash**
```bash
grep ERROR logs/app.log | cut -d' ' -f1 | sort | uniq -c
```

**bash**
```bash
grep -q 'disk full' logs/app.log; echo "app.log -> $?"
grep -q 'disk full' logs/app-2026-12-03.log; echo "app-2026-12-03.log -> $?"
```

**bash**
```bash
grep -C1 WARN logs/app.log
grep -rn 'PORT' --include='.env' .
```
