<!-- الخوارزميات: البحث الثنائي والترتيب بمخرجات حقيقية — https://codvara.blogspot.com/2026/12/algorithms.html -->

**search1.py**
```python
numbers = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
target = 23
 
for i, value in enumerate(numbers):
    if value == target:
        print("وجدته في الموضع", i)
        break
```

**binary.py**
```python
def binary_search(items, target):
    low, high = 0, len(items) - 1
    steps = 0
    while low <= high:
        steps += 1
        mid = (low + high) // 2
        print(f"الخطوة {steps}: المدى {low}..{high}، الوسط {mid} = {items[mid]}")
        if items[mid] == target:
            return mid, steps
        if items[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return None, steps
 
numbers = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
index, steps = binary_search(numbers, 23)
print("النتيجة:", index, "بعدد خطوات", steps)
```

**compare.py**
```python
import time
 
size = 1_000_000
numbers = list(range(size))
target = size - 1
 
start = time.perf_counter()
for i, value in enumerate(numbers):
    if value == target:
        linear_pos = i
        break
linear_time = time.perf_counter() - start
 
start = time.perf_counter()
binary_pos, steps = binary_search(numbers, target)
binary_time = time.perf_counter() - start
 
print("بحث خطي:", linear_pos, "في", round(linear_time, 4), "ثانية")
print("بحث ثنائي:", binary_pos, "في", steps, "خطوة،", round(binary_time, 6), "ثانية")
print("الفرق:", round(linear_time / binary_time), "مرة")
```

**sort1.py**
```python
import random, time
 
random.seed(7)
data = [random.randint(1, 10000) for _ in range(2000)]
 
def bubble_sort(items):
    items = items[:]
    n = len(items)
    for i in range(n):
        for j in range(n - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
    return items
 
start = time.perf_counter()
bubble = bubble_sort(data)
bubble_time = time.perf_counter() - start
 
start = time.perf_counter()
builtin = sorted(data)
builtin_time = time.perf_counter() - start
 
print("نفس الناتج:", bubble == builtin)
print("فقاعة:", round(bubble_time, 3), "ثانية")
print("sorted:", round(builtin_time, 6), "ثانية")
print("أول ثلاثة:", builtin[:3], "آخر ثلاثة:", builtin[-3:])
```

**ex.py**
```python
def find_index(items, target):
    low, high = 0, len(items) - 1
    steps = 0
    while low <= high:
        steps += 1
        mid = (low + high) // 2
        if items[mid] == target:
            return mid, steps
        if items[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return None, steps
 
prices = sorted([120, 200, 250, 90, 175, 300])
print("القائمة:", prices)
print(find_index(prices, 175))
print(find_index(prices, 180))
```
