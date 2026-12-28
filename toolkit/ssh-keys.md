<!-- SSH: مفتاح بدل كلمة المرور، من إنشائه إلى أول push — https://codvara.blogspot.com/2026/12/ssh-keys.html -->

**bash**
```bash
ssh -V
```

**bash**
```bash
ssh-keygen -t ed25519 -f cv_demo -N '' -C 'raad@codvara'
```

**bash**
```bash
ls -l cv_demo cv_demo.pub
```

**bash**
```bash
cat cv_demo.pub
```

**bash**
```bash
ssh-keygen -lf cv_demo.pub
```

**bash**
```bash
ssh -T -o StrictHostKeyChecking=accept-new git@github.com
```

**bash**
```bash
ssh-keygen -t ed25519 -f cv_ex -N 'demo-pass' -C 'raad@codvara'
```

**bash**
```bash
ssh-keygen -lf cv_ex.pub
```
