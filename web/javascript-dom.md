<!-- JavaScript في المتصفح: أول زر يعمل فعلًا (DOM) — https://codvara.blogspot.com/2026/12/javascript-dom.html -->

**dom.html**
```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<title>عداد بسيط</title>
<style>
body{font-family:system-ui,sans-serif;margin:0;min-height:100vh;
     display:flex;align-items:center;justify-content:center;background:#f8fafc}
.card{width:420px;padding:32px;border:1px solid #cbd5e1;border-radius:14px;
      background:#fff;text-align:center}
#count{display:block;font-size:72px;font-weight:700;margin:8px 0 16px}
button{font-size:22px;padding:10px 24px}
</style>
</head>
<body>
<div class="card">
  <h1>عدّاد</h1>
  <p>عدد الضغطات:</p>
  <span id="count">0</span>
  <button id="add">أضف واحدة</button>
</div>
<script>
const countEl = document.getElementById("count");
const button = document.getElementById("add");
 
button.addEventListener("click", () => {
  const next = Number(countEl.textContent) + 1;
  countEl.textContent = next;
});
</script>
</body>
</html>
```

**dom-ex.html**
```html
const countEl = document.getElementById("count");
 
document.getElementById("up").addEventListener("click", () => {
  countEl.textContent = Number(countEl.textContent) + 1;
});
 
document.getElementById("down").addEventListener("click", () => {
  const next = Number(countEl.textContent) - 1;
  countEl.textContent = next < 0 ? 0 : next;
});
```
