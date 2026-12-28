<!-- تعلم HTML وCSS من الصفر: ابنِ صفحتك الكاملة سطرًا سطرًا — https://codvara.blogspot.com/2026/12/html-css.html -->

**index.html**
```html
<!DOCTYPE html>
<html lang="ar"
<head>
    <meta charset="UTF-8"
    <meta name="viewport"
    <title>صفحتي الأولى</title>
</head>
<body>
    <h1>مرحبا</h1>
    <p>هذه أول صفحة أكتبها.</p>
</body>
</html>
```

**link.html**
```html
<link rel="stylesheet"
```

**style.css**
```css
body {
    font-family: system-ui, sans-serif;
    line-height: 1.8
    color: #222;
    background: #fafafa;
    margin: 0
}

h1 {
    color: #0b2340;
}
```

**selectors.css**
```css
/* كل الفقرات */
p { color: #444; }

/* كل عنصر يحمل class
.note { background: #fff8e1; padding: 12px; }

/* العنصر الذي يحمل id="intro"
#intro { font-size: 20px; }
```

**box.css**
```css
.card {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
    margin: 16px 0
}
```

**box-2.css**
```css
.card {
    width: 300px;
    padding: 20px;
    border: 1px solid #ddd;
}
```

**reset.css**
```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

**hero.css**
```css
.hero {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 300px;
    gap: 12px;
    text-align: center;
}
```

**lines.css**
```css
body {
    font-size: 18px;
    line-height: 1.8
}
```

**font.html**
```html
<link rel="preconnect"
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap"
```

**media.css**
```css
.cards {
    display: grid;
    grid-template-columns: repeat
    gap: 16px;
}

@media (max-width: 700px) {
    .cards {
        grid-template-columns: 1fr;
    }
}
```

**project.html**
```html
<!DOCTYPE html>
<html lang="ar"
<head>
    <meta charset="UTF-8"
    <meta name="viewport"
    <title>صفحتي الشخصية</title>
    <link rel="stylesheet"
</head>
<body>
    <header class
        <h1>رائد</h1>
        <nav>
            <a href="#about"
            <a href="#work"
            <a href="#contact"
        </nav>
    </header>

    <main
        <section id="about"
            <h2>مرحبا</h2>
            <p>أتعلم تطوير الويب وأكتب ما أتعلمه.</p>
        </section>

        <section id="work"
            <h2>أعمالي</h2>
            <div class
                <article class
                    <h3>صفحة وصفة</h3>
                    <p>HTML وCSS فقط.</p>
                </article>
                <article class
                    <h3>قائمة مهام</h3>
                    <p>HTML وCSS وJavaScript.</p>
                </article>
                <article class
                    <h3>صفحة هبوط</h3>
                    <p>تخطيط بشبكة واستجابة.</p>
                </article>
            </div>
        </section>
    </main

    <footer id="contact"
        <p>تواصل: example@example.com</p>
    </footer>
</body>
</html>
```

**project.css**
```css
* { box-sizing: border-box; }

body {
    font-family: system-ui, sans-serif;
    line-height: 1.8
    margin: 0
    color: #222;
    background: #fafafa;
}

.site-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 24px;
    background: #0b2340;
    color: #fff;
}

.site-header h1 { font-size: 22px; margin: 0
.site-header a { color: #fff; text-decoration: none; margin-inline-start: 16px; }

main

.hero {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    text-align: center;
    padding: 40px 0
}

.cards {
    display: grid;
    grid-template-columns: repeat
    gap: 16px;
}

.card {
    background: #fff;
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 16px;
}

.site-footer {
    text-align: center;
    padding: 24px;
    color: #666;
}

@media (max-width: 700px) {
    .cards { grid-template-columns: 1fr; }
    .site-header { flex-direction: column; gap: 8px; }
}
```

**fix.css**
```css
img { max-width: 100
```

**ans1.css**
```css
body {
    font-family: system-ui, sans-serif;
    line-height: 1.8
    padding: 24px;
}
```

**ans2.css**
```css
nav {
    display: flex;
    gap: 16px;
}

@media (max-width: 700px) {
    nav { flex-direction: column; }
}
```

**ans3.css**
```css
.cards {
    display: grid;
    grid-template-columns: repeat
    gap: 16px;
}

.card {
    background: #fff;
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 16px;
}

@media (max-width: 700px) {
    .cards { grid-template-columns: 1fr; }
}
```
