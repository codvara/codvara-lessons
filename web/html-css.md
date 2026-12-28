<!-- تعلم HTML وCSS من الصفر: ابنِ صفحتك الكاملة سطرًا سطرًا — https://codvara.blogspot.com/2026/12/html-css.html -->

**index.html**
```html
<!DOCTYPE html>
<html lang=<span class="s">"ar"
<head>
    <meta charset=<span class="s">"UTF-8"
    <meta name=<span class="s">"viewport"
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
<link rel=<span class="s">"stylesheet"
```

**style.css**
```css
body {
    font-family: system-ui, sans-serif;
    line-height: <span class="n">1.8
    color: <span class="c">#222;
    background: <span class="c">#fafafa;
    margin: <span class="n">0
}

h1 {
    color: <span class="c">#0b2340;
}
```

**selectors.css**
```css
/* كل الفقرات */
p { color: <span class="c">#444; }

/* كل عنصر يحمل <span class="k">class
.note { background: <span class="c">#fff8e1; padding: 12px; }

/* العنصر الذي يحمل id=<span class="s">"intro"
<span class="c">#intro { font-size: 20px; }
```

**box.css**
```css
.card {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    border: 1px solid <span class="c">#ddd;
    border-radius: 8px;
    margin: 16px <span class="n">0
}
```

**box-2.css**
```css
.card {
    width: 300px;
    padding: 20px;
    border: 1px solid <span class="c">#ddd;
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
    line-height: <span class="n">1.8
}
```

**font.html**
```html
<link rel=<span class="s">"preconnect"
<link href=<span class="s">"https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap"
```

**media.css**
```css
.cards {
    display: grid;
    grid-template-columns: <span class="f">repeat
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
<html lang=<span class="s">"ar"
<head>
    <meta charset=<span class="s">"UTF-8"
    <meta name=<span class="s">"viewport"
    <title>صفحتي الشخصية</title>
    <link rel=<span class="s">"stylesheet"
</head>
<body>
    <header <span class="k">class
        <h1>رائد</h1>
        <nav>
            <a href=<span class="s">"#about"
            <a href=<span class="s">"#work"
            <a href=<span class="s">"#contact"
        </nav>
    </header>

    <<span class="k">main
        <section id=<span class="s">"about"
            <h2>مرحبا</h2>
            <p>أتعلم تطوير الويب وأكتب ما أتعلمه.</p>
        </section>

        <section id=<span class="s">"work"
            <h2>أعمالي</h2>
            <div <span class="k">class
                <article <span class="k">class
                    <h3>صفحة وصفة</h3>
                    <p>HTML وCSS فقط.</p>
                </article>
                <article <span class="k">class
                    <h3>قائمة مهام</h3>
                    <p>HTML وCSS وJavaScript.</p>
                </article>
                <article <span class="k">class
                    <h3>صفحة هبوط</h3>
                    <p>تخطيط بشبكة واستجابة.</p>
                </article>
            </div>
        </section>
    </<span class="k">main

    <footer id=<span class="s">"contact"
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
    line-height: <span class="n">1.8
    margin: <span class="n">0
    color: <span class="c">#222;
    background: <span class="c">#fafafa;
}

.site-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 24px;
    background: <span class="c">#0b2340;
    color: <span class="c">#fff;
}

.site-header h1 { font-size: 22px; margin: <span class="n">0
.site-header a { color: <span class="c">#fff; text-decoration: none; margin-inline-start: 16px; }

<span class="k">main

.hero {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    text-align: center;
    padding: 40px <span class="n">0
}

.cards {
    display: grid;
    grid-template-columns: <span class="f">repeat
    gap: 16px;
}

.card {
    background: <span class="c">#fff;
    border: 1px solid <span class="c">#ddd;
    border-radius: 8px;
    padding: 16px;
}

.site-footer {
    text-align: center;
    padding: 24px;
    color: <span class="c">#666;
}

@media (max-width: 700px) {
    .cards { grid-template-columns: 1fr; }
    .site-header { flex-direction: column; gap: 8px; }
}
```

**fix.css**
```css
img { max-width: <span class="n">100
```

**ans1.css**
```css
body {
    font-family: system-ui, sans-serif;
    line-height: <span class="n">1.8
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
    grid-template-columns: <span class="f">repeat
    gap: 16px;
}

.card {
    background: <span class="c">#fff;
    border: 1px solid <span class="c">#ddd;
    border-radius: 8px;
    padding: 16px;
}

@media (max-width: 700px) {
    .cards { grid-template-columns: 1fr; }
}
```
