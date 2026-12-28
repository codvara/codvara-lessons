<!-- أنواع البيانات في Python: مرجع سريع بأمثلة تعمل — https://codvara.blogspot.com/2026/12/python-data-types.html -->

**kinds.py**
```python
price = 120          # int
rate = 0.14          # float
name = "codvara"     # str
is_open = True       # bool
nothing = None       # NoneType
 
print(type(price), type(rate), type(name), type(is_open), type(nothing))
```

**kinds.py**
```python
price = 120
rate = 0.14
 
print(price + 30)
print(price * rate)
print(price / 3)
print(price // 3)
print(price % 7)
print(2 ** 10)
```

**strings.py**
```python
title = "  أول درس في Python  "
 
print(len(title))
print(title.strip())
print(title.strip().upper())
print(title.strip().split(" "))
print("-".join(["a", "b", "c"]))
print(title[2:6])
```

**strings.py**
```python
name = "Raad"
print(f"مرحبًا {name}، لديك {3 + 4} دروس")
```

**listops.py**
```python
marks = [70, 85, 90]
marks.append(60)
print(marks)
print(len(marks))
print(sum(marks) / len(marks))
print(marks[0], marks[-1])
marks.sort()
print(marks)
print(marks[1:3])
```

**dictops.py**
```python
lesson = {"title": "الطرفية", "minutes": 45}
 
print(lesson["title"])
print(lesson.get("level", "غير محدد"))
lesson["level"] = "مبتدئ"
print(lesson)
print(list(lesson.keys()))
```

**setops.py**
```python
a = {1, 2, 3}
b = {3, 4}
print(a | b)
print(a & b)
print(3 in a)
point = (10, 20)
print(point[0], point[1])
```

**broken.py**
```python
age = "19"
print(age + 1)
```

**fixed.py**
```python
age = "19"
print(int(age) + 1)
print(str(19) + " سنة")
print(float("19.5") + 0.5)
```

**total.py**
```python
cart = [120, 200, 250]
discount = 0.10
 
total = sum(cart)
after = total * (1 - discount)
 
print(f"المجموع: {total}")
print(f"بعد الخصم: {after}")
print(f"بعد الخصم والضريبة: {round(after * 1.14, 2)}")
print(type(total), type(after))
```
