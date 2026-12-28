<!-- المتغيرات والدوال: أول برنامج يأخذ مدخلًا ويعطي نتيجة — https://codvara.blogspot.com/2026/12/variables-functions.html -->

**step1.py**
```python
name = "Raad"
lessons = 3
print(name, "أنهى", lessons, "دروس")
lessons = lessons + 1
print(name, "أنهى", lessons, "دروس")
```

**step2.py**
```python
def greet(name):
    return "مرحبًا " + name
 
message = greet("Raad")
print(message)
print(greet("Sara"))
```

**step3.py**
```python
def add(a, b):
    print("داخل الدالة")
    return a + b
 
print("قبل النداء")
result = add(3, 4)
print("بعد النداء:", result)
```

**step4.py**
```python
def add(a, b):
    print(a + b)
 
x = add(3, 4)
print("القيمة التي رجعت:", x)
```

**step5.py**
```python
def average(marks):
    return sum(marks) / len(marks)
 
def report(name, marks):
    return f"{name}: {average(marks)}"
 
print(report("Raad", [70, 85, 90]))
print(report("Sara", [100, 90]))
```

**step6.py**
```python
name = input("اكتب اسمك: ")
print("أهلًا", name)
```

**broken.py**
```python
def total(price, count):
    result = price * count
 
print(total(50, 3) + 1)
```

**fixed.py**
```python
def total(price, count):
    result = price * count
    return result
 
print(total(50, 3) + 1)
```

**ex.py**
```python
def vat(amount, rate=0.14):
    return round(amount * rate, 2)
 
def invoice(price, count):
    subtotal = price * count
    return {
        "subtotal": subtotal,
        "vat": vat(subtotal),
        "total": round(subtotal + vat(subtotal), 2),
    }
 
order = invoice(120, 3)
print(order)
print("الإجمالي:", order["total"])
```
