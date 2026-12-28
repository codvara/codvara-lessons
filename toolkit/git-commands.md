<!-- أوامر Git التي تستخدمها كل يوم: مرجع بمخرجاته الحقيقية — https://codvara.blogspot.com/2026/12/git-commands.html -->

**bash**
```bash
git init -b main
```

**bash**
```bash
git status
```

**bash**
```bash
git status
```

**bash**
```bash
git add app.py
git status
```

**bash**
```bash
git commit -m "first commit: app.py"
```

**bash**
```bash
git log --oneline
```

**bash**
```bash
git diff
```

**bash**
```bash
git add app.py
git diff --staged
```

**bash**
```bash
git commit -m "add goodbye line"
git log --oneline
```

**bash**
```bash
git switch -c feature/title
```

**bash**
```bash
git commit -am "add title line"
```

**bash**
```bash
git switch main
git merge feature/title
```

**bash**
```bash
git log --oneline --graph
```

**bash**
```bash
git stash
git status --short
git stash list
```

**bash**
```bash
git stash pop
git status --short
```

**bash**
```bash
git status --short
```

**bash**
```bash
git show --stat HEAD
```

**bash**
```bash
git reset --soft HEAD~1
git status --short
```

**bash**
```bash
git remote add origin https://github.com/example/shop.git
git remote -v
```

**bash**
```bash
git status --short
```

**bash**
```bash
git init -b main
git add .
git commit -m "two files"
git switch -c fix
git commit -am "fix a"
git switch main
git merge fix
git log --oneline
git reset --soft HEAD~1
git status --short
```
