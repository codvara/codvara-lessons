<!-- Node.js: أول خادم يعمل على جهازك — https://codvara.blogspot.com/2026/12/nodejs-server.html -->

**bash**
```bash
node --version
```

**server.js**
```javascript
const http = require("http");
 
const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8" });
  res.end("hello from node\n");
});
 
server.listen(3000, () => {
  console.log("listening on http://localhost:3000");
});
```

**bash**
```bash
node server.js
```

**bash**
```bash
curl -s -i http://localhost:3000/
```

**server.js**
```javascript
const http = require("http");
 
const server = http.createServer((req, res) => {
  if (req.url === "/") {
    res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8" });
    res.end("home\n");
  } else if (req.url === "/about") {
    res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8" });
    res.end("about page\n");
  } else {
    res.writeHead(404, { "Content-Type": "text/plain; charset=utf-8" });
    res.end("not found\n");
  }
});
 
server.listen(3000, () => {
  console.log("listening on http://localhost:3000");
});
```

**bash**
```bash
curl -s http://localhost:3000/
curl -s http://localhost:3000/about
```

**bash**
```bash
curl -s -i http://localhost:3000/missing
```

**server.js**
```javascript
const http = require("http");
 
const lessons = [
  { id: 1, title: "الطرفية" },
  { id: 2, title: "Git" },
];
 
const server = http.createServer((req, res) => {
  if (req.url === "/api/lessons") {
    res.writeHead(200, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify(lessons));
  } else {
    res.writeHead(404, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify({ error: "not found" }));
  }
});
 
server.listen(3000, () => {
  console.log("listening on http://localhost:3000");
});
```

**bash**
```bash
curl -s http://localhost:3000/api/lessons
```

**bash**
```bash
curl -s -i http://localhost:3000/api/lesson
```

**bash**
```bash
node server.js
```

**health.js**
```javascript
const http = require("http");
 
const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify({ ok: true, uptime: process.uptime() }));
  } else {
    res.writeHead(404, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify({ error: "not found" }));
  }
});
 
server.listen(3001, () => {
  console.log("listening on http://localhost:3001");
});
```

**bash**
```bash
node health.js
```

**bash**
```bash
curl -s -i http://localhost:3001/health
```
