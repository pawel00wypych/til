# Passing Command-Line Arguments to Python Programs | 03.12.2026 | 210 words

Python provides several ways to execute code from the command line. Here are five common methods and how they affect sys.argv.

**Test script**

```
import sys

if __name__ == '__main__':
    print('hello there!')
    print(repr(sys.argv))
```

**1. Run a python script with an argument:**

```
$ py main.py world
hello there!
['main.py', 'world']
```
All elements of sys.argv are strings.

**2. Run python module using ```-m``` with an argument (```sys.argv[0]``` will show you full path to the module):**

```
$ py -m main world
hello there!
['E:\\EXAMPLE\\python-project\\main.py', 'world']
```

**3. Run python with ```-c``` option:**

```
$ py -c "import sys; print(repr(sys.argv))" world
['-c', 'world']
```

**4. Run Python without a script or command:**
```
$ py
>>> import sys
>>> print(repr(sys.argv))
['']
```

**5. Read Python code from standard input using - :**
```
$ printf "import sys\nprint(repr(sys.argv))\n" | py - hello world 123
['-', 'hello', 'world', '123']
```

#### Additional tip:

You can use ```sys.orig_argv``` to print the full list of arguments passed to the interpreter including path to python executable and -c argument:

```
$ py -c "import sys; print(repr(sys.orig_argv))" world
['C:\\Users\\A\\AppData\\Local\\Programs\\Python\\Python315\\python.exe', '-c', 'import sys; print(repr(sys.orig_argv))', 'world']
```

**Key distinction:**

```sys.argv``` - arguments available to the running program.

```sys.orig_argv``` - original arguments passed to the Python interpreter.