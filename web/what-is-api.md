<!-- ما هو API؟ اطلب بيانات من خدمة أخرى بـfetch — https://codvara.blogspot.com/2026/12/what-is-api.html -->

**api.js**
```javascript
const http = require("http");
 
const lessons = [
  { id: 1, title: "الطرفية", minutes: 45 },
  { id: 2, title: "Git", minutes: 59 },
];
 
const server = http.createServer((req, res) => {
  if (req.url === "/api/lessons") {
    res.writeHead(200, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify(lessons));
  } else if (req.url === "/api/lessons/2") {
    res.writeHead(200, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify(lessons[1]));
  } else {
    res.writeHead(404, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify({ error: "not found" }));
  }
});
 
server.listen(4000, () => {
  console.log("api on http://localhost:4000");
});
```

**bash**
```bash
node api.js
```

**client.js**
```javascript
const res = await fetch("http://localhost:4000/api/lessons");
console.log(res.status, res.ok);
const data = await res.json();
console.log(data.length);
console.log(data[0].title);
```

**bash**
```bash
node client.js
```

**client2.js**
```javascript
const res = await fetch("http://localhost:4000/api/lessons/2");
const lesson = await res.json();
console.log(lesson);
console.log(lesson.title, lesson.minutes);
```

**bash**
```bash
node client2.js
```

**client3.js**
```javascript
const res = await fetch("http://localhost:4000/api/lesson/2");
console.log(res.status, res.ok);
const body = await res.json();
console.log(body);
```

**bash**
```bash
node client3.js
```

**client4.js**
```javascript
try {
  const res = await fetch("http://localhost:4999/api/lessons");
  console.log(res.status);
} catch (err) {
  console.log(err.message);
  console.log(err.cause.code);
}
```

**bash**
```bash
node client4.js
```

**bash**
```bash
node client.js
```

**ex.js**
```javascript
async function getLesson(id) {
  const res = await fetch(`http://localhost:4000/api/lessons/${id}`);
  if (!res.ok) {
    const err = await res.json();
    return `خطأ ${res.status}: ${err.error}`;
  }
  const lesson = await res.json();
  return `${lesson.title} (${lesson.minutes} دقيقة)`;
}
 
for (const id of [1, 2, 9]) {
  console.log(await getLesson(id));
}
```

**bash**
```bash
node ex.js
```
