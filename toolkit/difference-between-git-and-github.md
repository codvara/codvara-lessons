<!-- ما الفرق بين Git و GitHub؟ شرح شامل للمبتدئين مع أمثلة بسيطة — https://codvara.blogspot.com/2026/08/difference-between-git-and-github.html -->

**version.sh**
```bash
git --version
```

**init.sh**
```bash
mkdir myproject
cd myproject
git init
```

**readme.sh**
```bash
echo "# مشروعي"
git status --short
```

**add.sh**
```bash
git add README.md
git commit -m "أول حفظ"
```

**log.sh**
```bash
git log --oneline
```

**branch.sh**
```bash
git branch -M main
```

**remote.sh**
```bash
git remote add origin https://github.com/USERNAME/myproject.git
git push -u origin main
```

**feature.sh**
```bash
git checkout -b feature
git branch
```

**fetch.sh**
```bash
git fetch origin
git log HEAD..origin/main
```

**pull.sh**
```bash
git pull origin main
git push
```

**conflict.txt**
```text
<<<<<<< HEAD
نصك المحلي
=======
النص القادم من GitHub
>>>>>>> origin/main
```

**current.sh**
```bash
git branch --show-current
```

**fix.sh**
```bash
git checkout -b fix-old-bug
```

**commit.sh**
```bash
git commit -m "أصلح حساب الإجمالي عند قائمة فارغة"
```

**gitignore.txt**
```text
# اعتماديات تُعاد بناؤها بأمر واحد
node_modules/
venv/
__pycache__/

# أسرار لا تُرفع أبدًا
.env
*.key

# مخرجات البناء
dist/
build/

# ملفات النظام والمحرر
.DS_Store
.vscode/
```

**status.sh**
```bash
git status --short
 M app.txt
git restore app.txt
git status --short
```

**reset.sh**
```bash
git reset --soft HEAD~1
git status --short
```

**revert.sh**
```bash
git revert --no-edit HEAD
```

**graph.sh**
```bash
git log --graph --oneline --all --decorate
```
