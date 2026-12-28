<!-- chmod: من يقرأ ملفك ومن ينفّذه — https://codvara.blogspot.com/2026/12/chmod.html -->

**bash**
```bash
ls -l
```

**bash**
```bash
./run.sh
```

**bash**
```bash
chmod +x run.sh
ls -l run.sh
./run.sh
```

**bash**
```bash
chmod 600 key.txt
ls -l key.txt
```

**bash**
```bash
chmod g+r key.txt
ls -l key.txt
```

**bash**
```bash
umask
touch fresh.txt
ls -l fresh.txt
```

**bash**
```bash
./key.txt
```

**bash**
```bash
chmod 644 check.sh; chmod u+x check.sh; ls -l check.sh
chmod 700 check.sh; ls -l check.sh
```

**bash**
```bash
chmod u+x check.sh; ls -l check.sh; ./check.sh; chmod 700 check.sh; ls -l check.sh
```
