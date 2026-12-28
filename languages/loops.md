<!-- الحلقات Loops: ثلاث مسائل، ثلاثة حلول — https://codvara.blogspot.com/2026/12/loops.html -->

**sum1.py**
```python
marks = [70, 85, 90, 60]
total = 0
for mark in marks:
    total = total + mark
print(total)
print(total / len(marks))
```

**range1.py**
```python
for i in range(1, 5):
    print(i)
print("---")
for i in range(5):
    print(i)
```

**find1.py**
```python
prices = [120, 200, 250, 90]
for price in prices:
    if price > 150:
        print("أول سعر أكبر من 150:", price)
        break
else:
    print("لا يوجد")
```

**count1.py**
```python
count = 0
while count < 3:
    print("المحاولة", count + 1)
    count = count + 1
print("انتهت الحلقة")
```

**hang.py**
```python
count = 0
while count < 3:
    print("لن تنتهي")
```

**bash**
```bash
timeout 2 python3 hang.py > out.txt; echo exit=$?
```

**bash**
```bash
wc -l < out.txt
```

**offby1.py**
```python
marks = [70, 85, 90, 60]
for i, mark in enumerate(marks):
    print(i, mark)
```

**ex.py**
```python
marks = [70, 85, 90, 60, 45]
passed = 0
for mark in marks:
    if mark >= 50:
        passed += 1
print("ناجح:", passed, "من", len(marks))
print("النسبة:", round(passed / len(marks) * 100), "%")
```
