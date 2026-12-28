<!-- تصميم متجاوب: @media بثلاثة عروض مقيسة — https://codvara.blogspot.com/2026/12/responsive-design.html -->

**page.html**
```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<style>
body{font-family:system-ui,sans-serif;margin:0;padding:16px}
h1{font-size:28px;margin:0 0 10px}
nav{display:flex;gap:10px;margin-bottom:12px}
nav a{font-size:14px;color:#1d4ed8;text-decoration:none}
.cols{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.cols div{border:1px solid #cbd5e1;border-radius:8px;padding:10px;background:#f8fafc}
@media (max-width: 600px) {
  h1{font-size:20px}
  .cols{grid-template-columns:1fr}
  nav{display:none}
}
</style>
</head>
<body>
<h1>عنوان الصفحة</h1>
<nav><a href="#">الرئيسية</a><a href="#">الدروس</a><a href="#">عن الموقع</a></nav>
<div class="cols"><div>عمود ١</div><div>عمود ٢</div><div>عمود ٣</div></div>
</body>
</html>
```

**harness.html**
```html
<iframe id="f900" width="900" height="360" src="page.html"></iframe>
<iframe id="f620" width="620" height="360" src="page.html"></iframe>
<iframe id="f360" width="360" height="360" src="page.html"></iframe>
```
