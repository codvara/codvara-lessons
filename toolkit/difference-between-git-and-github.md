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
echo <span class="s">"# مشروعي"
git status --short
```

**add.sh**
```bash
git add README.md
git commit -m <span class="s">"أول حفظ"
```

**log.sh**
```bash
git log --oneline
```

**branch.sh**
```bash
git branch -M <span class="k">main
```

**remote.sh**
```bash
git remote add origin https:<span class="c">//github.com/USERNAME/myproject.git
git push -u origin <span class="k">main
```

**feature.sh**
```bash
git checkout -b feature
git branch
```

**fetch.sh**
```bash
git fetch origin
git log HEAD..origin/<span class="k">main
```

**pull.sh**
```bash
git pull origin <span class="k">main
git push
```

**conflict.txt**
```text
<<<<<<< HEAD
نصك المحلي
=======
النص القادم من GitHub
>>>>>>> origin/<span class="k">main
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
git commit -m <span class="s">"أصلح حساب الإجمالي عند قائمة فارغة"
```

**gitignore.txt**
```text
<span class="c"># اعتماديات تُعاد بناؤها بأمر واحد
node_modules/
venv/
__pycache__/

<span class="c"># أسرار لا تُرفع أبدًا
.env
*.key

<span class="c"># مخرجات البناء
dist/
build/

<span class="c"># ملفات النظام والمحرر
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
