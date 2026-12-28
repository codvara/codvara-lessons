<!-- HTTP من المتصفح: 200 و404 و301 بلا تخمين — https://codvara.blogspot.com/2026/12/http-status.html -->

**console**
```bash
const urls = [
  '/2026/12/loops.html',
  '/2026/12/does-not-exist.html',
  '/',
  '/feeds/posts/default?alt=json&max-results=1',
];
for (const u of urls) {
  const r = await fetch(u);
  const b = await r.blob();
  console.log(u, r.status, r.headers.get('content-type'), b.size);
}
```

**console**
```bash
const r = await fetch('/2026/12/does-not-exist.html');
if (!r.ok) {
  console.log('فشل:', r.status, r.statusText);
} else {
  const text = await r.text();
  console.log('نجح، الطول:', text.length);
}
```

**console**
```bash
const r = await fetch('/no-such-page-' + Date.now());
console.log(r.status, r.headers.get('content-type'));
```
