# Decimal objects arithmetic in Python | 05.12.2026 | 117 words

When remainder operator ```%``` is applied to Decimal objects, the sign of the result is the sign of the dividend 
rather than sign of the divisor:

```
>>> import decimal
>>> (-7) % 4
1
>>> -7 % 4
1
>>> decimal.Decimal(-7) % decimal.Decimal(4)
Decimal('-3')
>>> decimal.Decimal(-7) % 4
Decimal('-3')
>>> -7 % decimal.Decimal(4)
Decimal('-3')
```

The integer division operator ```//``` behaves analogously:
```
>>> -7 // 4
-2
>>> 7 // -4
-2
>>> decimal.Decimal(-7) // decimal.Decimal(4)
Decimal('-1')
>>> decimal.Decimal(7) // decimal.Decimal(-4)
Decimal('-1')
```

Decimal objects cannot generally be combined with floats or instances of fractions.Fraction in arithmetic operations.
```
>>> decimal.Decimal(7) + float(4)
Traceback (most recent call last):
  File "<python-input-73>", line 1, in <module>
    decimal.Decimal(7) + float(4)
    ~~~~~~~~~~~~~~~~~~~^~~~~~~~~~
TypeError: unsupported operand type(s) for +: 'decimal.Decimal' and 'float'
```

However, it is possible to use Python’s comparison operators to compare a Decimal instance ```x``` with another number ```y```.
```
>>> decimal.Decimal(7) == float(7)
True
```

### But why -7 % 4 gives 1 ?

Python ties % (modulo) directly to // (floor division), so the invariant always holds:
$$a = (a // b) \cdot b + (a \bmod b)
$$For -7 and 4:
1. Divide normally: $-7 / 4 = -1.75$.
2. Floor division rounds down toward $-\infty$: -7 // 4 == -2.
3. Solve for the remainder:
$$-7 = (-2) \cdot 4 + r \implies -7 = -8 + r \implies r = 1

$$On a number line, -8 is the greatest multiple of 4 that is less than or equal to -7. 



More info: https://docs.python.org/3/library/decimal.html#decimal.Decimal