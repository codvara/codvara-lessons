<!-- الفرق بين Front-End وBack-End | أيهما يجب أن تتعلم أولًا؟ — https://codvara.blogspot.com/2026/07/front-end-vs-back-end.html -->

**terminal**
```bash
curl -i http:<span class="c">//127.0.0.1:8000/
```

**terminal**
```bash
curl http:<span class="c">//127.0.0.1:8000/api/grades
```

**server.py**
```python
<span class="k">from

PAGE = <span class="s">""
<html lang=<span class="s">"ar"
<head><meta charset=<span class="s">"utf-8"
<body>
 <h1>درجات الطلاب</h1>

          <p id=<span class="s">"out"
 <script>

          <span class="f">fetch

          document.<span class="f">getElementById

          rows.<span class="f">map
 });
 </script>
</body>
</html><span class="s">""

DATA =
          <span class="s">'[{"name": "Sara", "grade": 92}, {"name": "Ali", "grade":
            88}]'

<span class="k">class

          <span class="k">def

          <span class="k">if

          body, ctype, code = DATA,
          <span class="s">"application/json; charset=utf-8"

          <span class="k">elif

          body, ctype, code = PAGE,
          <span class="s">"text/html; charset=utf-8"
 <span class="k">else

          body, ctype, code = <span class="s">"not found"

          <span class="k">self

          <span class="k">self

          <span class="k">self

          <span class="k">self

<span class="f">HTTPServer
```

**terminal**
```bash
curl -s -o /dev/<span class="k">null
```

**terminal**
```bash
head -<span class="n">3
```

**server.py**
```python
<span class="k">elif

          body, ctype, code = <span class="s">'{"count": 2}'
```

**terminal**
```bash
curl -i http:<span class="c">//127.0.0.1:8000/api/count
```
