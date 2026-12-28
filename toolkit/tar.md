<!-- tar: احزم مشروعًا كاملًا في ملف واحد — https://codvara.blogspot.com/2026/12/tar.html -->

**bash**
```bash
tar czf project.tar.gz project
tar tzf project.tar.gz
tar xzf project.tar.gz -C out
```

**bash**
```bash
tar czf project.tar.gz project
ls -l project.tar.gz
```

**bash**
```bash
tar cf project.tar project
ls -l project.tar
```

**bash**
```bash
tar tzf project.tar.gz
```

**bash**
```bash
mkdir -p out
tar xzf project.tar.gz -C out
find out -type f | sort
diff -r project out/project; echo "diff exit -> $?"
```

**bash**
```bash
tar xzf project.tar.gz -O project/config.ini
```

**bash**
```bash
mkdir -p one
tar xzf project.tar.gz -C one project/config.ini
find one -type f | sort
```
