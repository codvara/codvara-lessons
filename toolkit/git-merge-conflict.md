<!-- git branch وmerge: تعارض حقيقي وكيف تحلّه سطرًا سطرًا — https://codvara.blogspot.com/2026/12/git-merge-conflict.html -->

**bash**
```bash
git init -b main
```

**price.py**
```python
price = 100
```

**bash**
```bash
git add price.py
git commit -m "start with price 100"
```

**bash**
```bash
git switch -c raise
```

**bash**
```bash
git commit -am "raise price to 120"
```

**bash**
```bash
git switch main
git commit -am "lower price to 90"
```

**bash**
```bash
git merge raise
```

**bash**
```bash
git status
```

**bash**
```bash
cat price.py
```

**bash**
```bash
git status --short
```

**price.py**
```python
price = 110
```

**bash**
```bash
git add price.py
git status --short
```

**bash**
```bash
git commit -m "settle price at 110 after both changes"
```

**bash**
```bash
git log --oneline --graph
```

**bash**
```bash
git merge raise
```

**bash**
```bash
git merge --abort
git status --short
git log --oneline -1
```

**bash**
```bash
git init -b main
git add title.py
git commit -m "start"
git switch -c rename
git commit -am "capital C"
git switch main
git commit -am "add site"
git merge rename
cat title.py
```

**title.py**
```python
title = "Codvara site"
```

**bash**
```bash
git add title.py
git commit -m "merge rename, keep site"
git log --oneline --graph
```
