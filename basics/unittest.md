<!-- كيف تختبر كودك: unittest من أول اختبار — https://codvara.blogspot.com/2026/12/unittest.html -->

**shop.py**
```python
VAT = 0.14
 
def subtotal(prices):
    return sum(prices)
 
def apply_discount(total):
    if total > 500:
        return total * 0.9
    return total
 
def total_after_tax(prices):
    return round(apply_discount(subtotal(prices)) * (1 + VAT), 2)
 
if __name__ == "__main__":
    order = [120, 200, 250]
    print("المجموع قبل الضريبة:", subtotal(order))
    print("الإجمالي بعد الخصم والضريبة:", total_after_tax(order))
```

**bash**
```bash
python3 shop.py
```

**bash**
```bash
python3 -c "from shop import apply_discount, total_after_tax; print(apply_discount(500)); print(total_after_tax([300,200]))"
```

**test_first.py**
```python
from shop import total_after_tax
 
def test_big_order():
    assert total_after_tax([120, 200, 250]) == 584.82
 
test_big_order()
print("نجح")
```

**bash**
```bash
python3 test_first.py
```

**test_first.py**
```python
from shop import total_after_tax
 
def test_big_order():
    assert total_after_tax([120, 200, 250]) == 584.82
 
def test_order_of_exactly_500():
    assert total_after_tax([300, 200]) == 513.0
 
test_big_order()
test_order_of_exactly_500()
print("نجح")
```

**bash**
```bash
python3 test_first.py
```

**shop.py**
```python
def apply_discount(total):
    if total >= 500:
        return total * 0.9
    return total
```

**bash**
```bash
python3 test_first.py
```

**test_shop.py**
```python
import unittest
from shop import subtotal, apply_discount, total_after_tax
 
class TestShop(unittest.TestCase):
    def test_subtotal_adds_prices(self):
        self.assertEqual(subtotal([100, 50, 25]), 175)
 
    def test_no_discount_below_500(self):
        self.assertEqual(apply_discount(499), 499)
 
    def test_discount_at_exactly_500(self):
        self.assertEqual(apply_discount(500), 450)
 
    def test_discount_above_500(self):
        self.assertEqual(apply_discount(600), 540)
 
    def test_total_with_tax(self):
        self.assertEqual(total_after_tax([120, 200, 250]), 584.82)
 
    def test_empty_order(self):
        self.assertEqual(total_after_tax([]), 0)
 
if __name__ == "__main__":
    unittest.main()
```

**bash**
```bash
python3 -m unittest -v test_shop
```

**bash**
```bash
python3 -m unittest test_shop
```
