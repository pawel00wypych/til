# String operations | 11.12.2026 | 290 words

Out of range slice indexes are handled gracefully when used for slicing:
```
>>> example = 'banana'
>>> example[3:7]
'ana'
>>> example[-7:3]
'ban'
>>> example[-6:3]
'ban'
>>> example[-5:3]
'an'
```

Strings cannot be changed - they are immutable, but ```str.join()``` or ```io.StringIO``` can be used to efficiently construct strings from multiple fragments:
```
>>> example[0] = 'N'
Traceback (most recent call last):
  File "<python-input-74>", line 1, in <module>
    example[0] = 'N'
    ~~~~~~~^^^
TypeError: 'str' object does not support item assignment
>>> 'N'.join(example)
'bNaNnNaNnNa'
>>> example
'banana'
>>> ' '.join((example, example))
'banana banana'
```

If you need a different string, you should create a new one:
```
>>> new_string = 'B' + example[1:]
>>> new_string
'Banana'
```

In slicing the start is always included, and the end always excluded:
```
>>> new_string[0:3]
'Ban'
>>> new_string[1:3]
'an'
```

If you don’t want characters prefaced by \ to be interpreted as special characters, you can use raw strings by adding an r before the first quote:
```
>>> normal = '\this is \new string'
>>> raw = r'\this is \new string'
>>> print(normal)
        his is 
ew string
>>> print(raw)
\this is \new string
```

Two or more string literals (i.e. the ones enclosed between quotes) next to each other are automatically concatenated:
```
>>> 'String ' 'literals' ' concatenated.'
'String literals concatenated.'
>>> 'String ' 'literals' ' concatenated.' example
  File "<python-input-88>", line 1
    'String ' 'literals' ' concatenated.' example
                                          ^^^^^^^
SyntaxError: invalid syntax
>>> 'String ' 'literals' ' concatenated.' + example
'String literals concatenated.banana'
```

Strings can be concatenated (glued together) with the + operator, and repeated with *:
```
'3 ' + example + 's: ' + 3 * (example + ' ')
'3 bananas: banana banana banana '
```

More information: https://docs.python.org/3/builtins/stdtypes.html#textseq