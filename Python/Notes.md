# 🐍 Python — Complete Interview Preparation Guide

### Senior-Level Notes: Under the Hood + Industry Knowledge + Tricky Interview Questions

> Prepared for EPAM Full-Time Conversion Interview

---

# TABLE OF CONTENTS

1. [01 — Basics](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#01-basics)
2. [02 — Control Flow](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#02-control-flow)
3. [03 — Functions](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#03-functions)
4. [04 — Data Structures](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#04-data-structures)
5. [05 — Modules & Packages](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#05-modules--packages)
6. [06 — OOP](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#06-oop)
7. [07 — File & Exception Handling](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#07-file--exception-handling)
8. [08 — Advanced Topics](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#08-advanced-topics)
9. [Master Interview Q&A Bank](https://claude.ai/chat/97519acf-0508-4e2c-92ec-75fa63ec7d11#master-interview-qa-bank)

---

# 01 — BASICS

## 1.1 How Python Executes Code (Under the Hood)

Python is **not purely interpreted** — it's **compiled to bytecode first**, then interpreted by the CPython VM.

```
Your .py file
    ↓  (lexer → parser → AST → compiler)
.pyc bytecode (stored in __pycache__)
    ↓  (CPython VM — stack-based interpreter)
Execution on your machine
```

**Key Points:**

- The CPython interpreter is written in C
- Bytecode is platform-independent but version-specific
- `dis` module lets you inspect bytecode:

```python
import dis
def add(a, b): return a + b
dis.dis(add)
# LOAD_FAST 0 (a)
# LOAD_FAST 1 (b)
# BINARY_ADD
# RETURN_VALUE
```

## 1.2 Variables and Memory Model

Python variables are **not containers** — they are **labels (references/pointers)** to objects in memory.

```python
x = 300
y = 300
print(x is y)  # False — two different int objects

x = 5
y = 5
print(x is y)  # True — CPython interns small ints (-5 to 256)
```

**Under the Hood — Object Structure (CPython):** Every Python object has:

- `ob_refcnt` — reference count (for garbage collection)
- `ob_type` — pointer to the type object
- `ob_val` — the actual value

```python
import sys
x = [1, 2, 3]
print(sys.getrefcount(x))  # At least 2: one for x, one for the argument to getrefcount
```

**String Interning:**

```python
a = "hello"
b = "hello"
print(a is b)  # True — CPython interns short strings that look like identifiers

a = "hello world"
b = "hello world"
print(a is b)  # May be False — strings with spaces may not be interned
```

## 1.3 Data Types — Deep Dive

### Mutable vs Immutable

|Immutable|Mutable|
|---|---|
|int, float, complex|list|
|str|dict|
|tuple|set|
|frozenset|bytearray|
|bytes|user-defined classes (by default)|

**Why does immutability matter?**

- Immutable objects are **hashable** — can be used as dict keys / set members
- Immutable objects are **thread-safe** by nature
- CPython can intern/cache them for performance

```python
# Dangerous mutable default argument — classic bug
def append_to(element, to=[]):
    to.append(element)
    return to

print(append_to(1))  # [1]
print(append_to(2))  # [1, 2]  ← SURPRISE! The default list is shared across calls
# Fix:
def append_to(element, to=None):
    if to is None:
        to = []
    to.append(element)
    return to
```

### Numbers Under the Hood

```python
# Python integers are ARBITRARY PRECISION — no overflow
x = 10 ** 1000  # Works perfectly, unlike C/Java int

# Floats are IEEE 754 double precision
0.1 + 0.2 == 0.3  # False! Classic floating point issue
# 0.1 + 0.2 = 0.30000000000000004

# Use decimal for precision
from decimal import Decimal
Decimal('0.1') + Decimal('0.2') == Decimal('0.3')  # True
```

## 1.4 Dynamic Typing and Type System

Python uses **duck typing** — "If it walks like a duck and quacks like a duck, it's a duck."

```python
# Python checks types at RUNTIME, not compile time
def process(data):
    return data.upper()  # Will fail at runtime if data isn't a string

# Type annotations (Python 3.5+) are hints only, NOT enforced by the interpreter
def greet(name: str) -> str:
    return "Hello " + name

greet(42)  # No error from Python itself! Needs mypy/pyright to catch this
```

## 1.5 I/O and the `print` Function

```python
# print() signature
print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)

# Useful patterns
print("a", "b", "c", sep="-")     # a-b-c
print("Loading...", end="")        # No newline
print("done")

# Fast output (competitive programming / performance)
import sys
sys.stdout.write("faster\n")  # Bypasses Python's overhead

# f-strings (Python 3.6+) — fastest string formatting
name = "EPAM"
print(f"Hello {name!r}")         # Hello 'EPAM'
print(f"{3.14159:.2f}")          # 3.14
print(f"{1000000:,}")            # 1,000,000
print(f"{42:08b}")               # 00101010 (binary, zero-padded)
```

## 1.6 Operators — Tricky Behaviors

```python
# // is floor division, not just integer division
7 // 2    # 3
-7 // 2   # -4  ← Floor toward negative infinity (not truncation!)

# % operator — result has same sign as DIVISOR in Python
-7 % 2    # 1   (not -1 like in C/Java)
7 % -2    # -1

# Augmented assignment with immutables vs mutables
x = [1, 2, 3]
y = x
x += [4]       # MUTATES in place for lists (calls __iadd__)
print(y)       # [1, 2, 3, 4]  ← y sees the change!

x = (1, 2, 3)
y = x
x += (4,)      # Creates NEW tuple (immutable)
print(y)       # (1, 2, 3)  ← y unchanged

# Chained comparisons — Python evaluates them differently than most languages
1 < 2 < 3      # True — evaluates as (1 < 2) and (2 < 3)
1 < 2 > 0      # True
```

---

# 02 — CONTROL FLOW

## 2.1 if/elif/else — Under the Hood

Python evaluates truthiness using `__bool__` and `__len__`:

```python
# Falsy values: None, False, 0, 0.0, '', [], {}, (), set(), b''
# Everything else is truthy

# Python looks for __bool__ first, then __len__
class Empty:
    def __len__(self): return 0

bool(Empty())  # False — because __len__ returns 0
```

**Ternary (Conditional Expression):**

```python
result = "yes" if condition else "no"
# Evaluates lazily — only evaluates the chosen branch
```

## 2.2 Loops — Deep Dive

### The `for` Loop Protocol

Python's `for` loop calls `iter()` on the iterable, then repeatedly calls `next()`:

```python
# What actually happens:
for x in [1, 2, 3]:
    print(x)

# Is equivalent to:
_iter = iter([1, 2, 3])
while True:
    try:
        x = next(_iter)
        print(x)
    except StopIteration:
        break
```

```python
# enumerate — returns (index, value) tuples
for i, val in enumerate(['a', 'b', 'c'], start=1):
    print(i, val)

# zip — stops at shortest iterable
for a, b in zip([1,2,3], ['x','y']):
    print(a, b)  # Only prints 2 pairs!

# zip_longest
from itertools import zip_longest
list(zip_longest([1,2,3], ['x','y'], fillvalue=None))

# Looping over dict
d = {'a': 1, 'b': 2}
for key in d:           # iterates over keys (default)
for key in d.keys():    # same
for val in d.values():  # values only
for k, v in d.items():  # key-value pairs
```

### Loop Control

```python
# else clause on loops — runs if loop completed WITHOUT break
for i in range(10):
    if i == 5:
        break
else:
    print("No break occurred")  # NOT printed here

# Useful pattern: search with for/else
def find_prime(numbers):
    for n in numbers:
        for i in range(2, n):
            if n % i == 0:
                break
        else:
            return n  # Found a prime!
    return None
```

## 2.3 Pattern Matching (Python 3.10+) — `match/case`

Structural pattern matching is NOT just a `switch` statement — it's far more powerful:

```python
def process(command):
    match command:
        case {"action": "buy", "item": item, "qty": qty}:
            print(f"Buying {qty} of {item}")
        case {"action": "sell", "item": item}:
            print(f"Selling {item}")
        case [x, y]:           # Matches any 2-element sequence
            print(f"Point: {x}, {y}")
        case str() as s:        # Type check + capture
            print(f"String: {s}")
        case None:
            print("Nothing")
        case _:                 # Wildcard (always matches)
            print("Unknown")

# Guards with if
match point:
    case (x, y) if x == y:
        print(f"On diagonal: {x}")
    case (x, y):
        print(f"Off diagonal: {x}, {y}")
```

**Under the Hood:** Pattern matching uses `__match_args__` on classes and various dunder protocols. It does NOT fall through like C switch.

---

# 03 — FUNCTIONS

## 3.1 Function Objects — First-Class Citizens

Functions in Python are **objects** — instances of `function` type. They have attributes:

```python
def greet(name: str) -> str:
    """Says hello."""
    return f"Hello {name}"

print(greet.__name__)       # greet
print(greet.__doc__)        # Says hello.
print(greet.__annotations__)# {'name': <class 'str'>, 'return': <class 'str'>}
print(greet.__code__)       # code object
print(greet.__globals__)    # module globals dict
```

## 3.2 Parameters — The Full Picture

```python
# All 5 kinds of parameters:
def func(pos_only, /, normal, *, kw_only, **kwargs):
    pass

# pos_only: can ONLY be passed positionally (Python 3.8+)
# normal: can be positional or keyword
# kw_only: MUST be passed by keyword (after bare *)
# **kwargs: catches remaining keyword args

def greet(name, /, greeting="Hello", *, punctuation="!"):
    return f"{greeting} {name}{punctuation}"

greet("Alice")                        # Hello Alice!
greet("Alice", "Hi", punctuation=".") # Hi Alice.
greet(name="Alice")                   # TypeError! name is positional-only
```

**Argument Passing — Call by Object Reference:**

```python
# Python uses "call by object reference" — NOT call by value, NOT call by reference
# The variable inside the function is a NEW binding to the SAME object

def mutate(lst):
    lst.append(99)     # Mutates the original object
    lst = [0, 0, 0]   # Rebinds the LOCAL variable, doesn't affect original

x = [1, 2, 3]
mutate(x)
print(x)  # [1, 2, 3, 99]  — append worked, rebinding didn't
```

## 3.3 Scope — LEGB Rule

Python resolves names in this order: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)  # "local"
    inner()
    print(x)      # "enclosing"

outer()
print(x)          # "global"
```

**`global` and `nonlocal`:**

```python
counter = 0

def increment():
    global counter    # Modify the global binding
    counter += 1

def make_counter():
    count = 0
    def increment():
        nonlocal count  # Modify the enclosing scope's binding
        count += 1
        return count
    return increment

c = make_counter()
print(c())  # 1
print(c())  # 2
```

## 3.4 Closures — Under the Hood

A **closure** is a function that remembers the environment it was created in.

```python
def multiplier(factor):
    def multiply(x):
        return x * factor  # 'factor' is a free variable — captured from enclosing scope
    return multiply

double = multiplier(2)
triple = multiplier(3)

print(double.__closure__)        # (<cell at 0x...>,)
print(double.__closure__[0].cell_contents)  # 2
```

**Classic Closure Bug:**

```python
# WRONG — all closures capture the same 'i' variable (late binding)
funcs = [lambda: i for i in range(5)]
print([f() for f in funcs])  # [4, 4, 4, 4, 4]

# FIX — capture value at creation time using default argument
funcs = [lambda i=i: i for i in range(5)]
print([f() for f in funcs])  # [0, 1, 2, 3, 4]
```

## 3.5 Lambda Functions

Lambdas are anonymous, single-expression functions. They're syntactic sugar:

```python
# These are equivalent:
f = lambda x, y: x + y
def f(x, y): return x + y

# Common use cases:
sorted(data, key=lambda x: x['age'])
map(lambda x: x**2, [1,2,3])
filter(lambda x: x > 0, [-1, 2, -3, 4])

# Lambdas can't contain statements (no assignment, no if/else blocks)
# Use them for SHORT, simple operations; use named functions for complex logic
```

## 3.6 Decorators — Deep Dive

A decorator is a **callable that takes a function and returns a function**.

```python
import functools
import time

# Basic decorator
def timer(func):
    @functools.wraps(func)  # CRITICAL: preserves __name__, __doc__, etc.
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"{func.__name__} took {end-start:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(0.1)

# This is EXACTLY equivalent to:
slow_function = timer(slow_function)
```

**Decorator with Arguments (Decorator Factory):**

```python
def retry(max_attempts=3, exceptions=(Exception,)):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    if attempt == max_attempts - 1:
                        raise
                    print(f"Attempt {attempt+1} failed: {e}, retrying...")
        return wrapper
    return decorator

@retry(max_attempts=3, exceptions=(ConnectionError,))
def fetch_data(url):
    ...
```

**Class-based Decorator:**

```python
class memoize:
    def __init__(self, func):
        functools.update_wrapper(self, func)
        self.func = func
        self.cache = {}

    def __call__(self, *args):
        if args not in self.cache:
            self.cache[args] = self.func(*args)
        return self.cache[args]

@memoize
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

**Stacking Decorators:**

```python
@decorator_a
@decorator_b
def func(): pass

# Equivalent to:
func = decorator_a(decorator_b(func))
# decorator_b wraps func FIRST, then decorator_a wraps that
```

## 3.7 Recursion — Under the Hood

Python has a **default recursion limit of 1000** (sys.getrecursionlimit()).

```python
import sys
sys.setrecursionlimit(10000)  # Increase, but risk stack overflow

# Each recursive call adds a frame to the call stack
# Frame contains: local variables, code pointer, return address

# Tail call optimization: Python does NOT do this (unlike Haskell, Scheme)
# So deep recursion = risk of RecursionError

# Memoization for recursive functions
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2: return n
    return fib(n-1) + fib(n-2)

# Convert recursion to iteration for production code
def fib_iter(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

---

# 04 — DATA STRUCTURES

## 4.1 Lists — Under the Hood

CPython lists are **dynamic arrays of pointers** (not linked lists).

```python
# Internal structure:
# - ob_item: array of PyObject* pointers
# - ob_size: current number of elements
# - allocated: current capacity (always >= ob_size)

# Growth factor: approximately 1.125 (over-allocates to amortize cost)
# When list is full: new_capacity = old_capacity + old_capacity // 8 + (3 or 6)
```

**Time Complexities:**

|Operation|Complexity|Why|
|---|---|---|
|`l[i]`|O(1)|Direct index into array|
|`l.append(x)`|O(1) amortized|Pre-allocated space|
|`l.pop()`|O(1)|Remove from end|
|`l.insert(i, x)`|O(n)|Must shift elements|
|`l.pop(0)`|O(n)|Must shift all elements|
|`x in l`|O(n)|Linear scan|
|`l.sort()`|O(n log n)|Timsort|

```python
# Key list operations
lst = [3, 1, 4, 1, 5, 9]

# Slicing — creates a SHALLOW COPY
sub = lst[1:4]     # [1, 4, 1]
rev = lst[::-1]    # reversed

# sort() vs sorted()
lst.sort()              # In-place, returns None
new = sorted(lst)       # Returns new list, original unchanged

# Sorting with key
people = [("Alice", 30), ("Bob", 25), ("Charlie", 35)]
people.sort(key=lambda p: p[1])  # Sort by age

# Multiple sort keys
from operator import itemgetter
people.sort(key=itemgetter(1, 0))  # Sort by age, then name

# list.copy() vs copy.deepcopy()
import copy
a = [[1, 2], [3, 4]]
b = a.copy()            # Shallow: inner lists are SAME objects
c = copy.deepcopy(a)    # Deep: completely independent copy
b[0].append(99)
print(a[0])             # [1, 2, 99] — a is affected by shallow copy!
print(c[0])             # [1, 2] — c is unaffected
```

## 4.2 Tuples vs Lists

```python
# Tuples are IMMUTABLE — stored more efficiently
import sys
lst = [1, 2, 3, 4, 5]
tpl = (1, 2, 3, 4, 5)
print(sys.getsizeof(lst))   # 104 bytes
print(sys.getsizeof(tpl))   # 80 bytes

# Tuple packing/unpacking
a, b, c = 1, 2, 3           # Unpacking
a, *rest = [1, 2, 3, 4]     # Extended unpacking
*start, last = [1, 2, 3, 4]
a, *middle, z = [1,2,3,4,5] # first=1, middle=[2,3,4], last=5

# Swap without temp variable (uses tuple packing/unpacking internally)
a, b = b, a
```

## 4.3 Dictionaries — Under the Hood (Python 3.7+)

Since Python 3.7, dicts **maintain insertion order** (guaranteed as language spec from 3.7).

**Internal Structure (Compact dict, Python 3.6+):**

- Hash table with open addressing
- Separate arrays for hash indices and (key, value) entries
- Entries array preserves insertion order

```python
# Hash lookup process:
# 1. Compute hash(key)
# 2. Map to slot: slot = hash % table_size
# 3. If collision: probe (linear or quadratic)
# 4. Check key equality

d = {}
d['name'] = 'Alice'  # hash('name') → finds empty slot → stores

# dict.get() vs d[key]
d.get('missing', 'default')  # Returns 'default', no KeyError
d['missing']                 # Raises KeyError

# defaultdict — auto-creates default values
from collections import defaultdict
word_count = defaultdict(int)
for word in "the cat sat on the mat".split():
    word_count[word] += 1  # No KeyError on first access!

# Counter — specialized dict for counting
from collections import Counter
c = Counter("abracadabra")
c.most_common(3)   # [('a', 5), ('b', 2), ('r', 2)]
```

**Time Complexities:**

|Operation|Average|Worst (hash collision)|
|---|---|---|
|`d[k]`|O(1)|O(n)|
|`d[k] = v`|O(1)|O(n)|
|`k in d`|O(1)|O(n)|
|`del d[k]`|O(1)|O(n)|

```python
# dict.setdefault()
d.setdefault('key', []).append('value')  # Atomic get-or-create

# Merging dicts (Python 3.9+)
merged = d1 | d2          # Returns new dict
d1 |= d2                   # In-place update

# Dict comprehensions
squares = {x: x**2 for x in range(10)}
filtered = {k: v for k, v in d.items() if v > 0}
inverted = {v: k for k, v in d.items()}
```

## 4.4 Sets — Under the Hood

Sets are implemented as **hash tables with only keys** (no values).

```python
# Sets use __hash__ and __eq__ for membership testing
s = {1, 2, 3, 4, 5}

# O(1) average membership test
3 in s   # True
10 in s  # False

# Set operations
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
a | b    # Union: {1,2,3,4,5,6}
a & b    # Intersection: {3,4}
a - b    # Difference: {1,2}
a ^ b    # Symmetric difference: {1,2,5,6}

# frozenset — immutable, hashable set (can be dict key or set member)
fs = frozenset([1, 2, 3])
d = {fs: "frozen"}  # Valid!
```

## 4.5 Comprehensions — Full Syntax and Internals

```python
# List comprehension
squares = [x**2 for x in range(10) if x % 2 == 0]

# Under the hood: creates a new scope (unlike Python 2!)
# The loop variable doesn't leak into the enclosing scope
x = 100
result = [x for x in range(5)]  # This x is local to comprehension
print(x)  # Still 100 in Python 3! (Was 4 in Python 2)

# Nested comprehensions
matrix = [[1,2,3],[4,5,6],[7,8,9]]
flat = [elem for row in matrix for elem in row]  # [1,2,3,4,5,6,7,8,9]
# Order: outer loop first, inner loop second (read left to right)

# Dict comprehension
d = {k: v for k, v in zip(keys, values)}

# Set comprehension
unique_lengths = {len(word) for word in words}

# Generator expression (lazy evaluation — not a comprehension per se)
gen = (x**2 for x in range(1000000))  # Doesn't compute anything yet!
next(gen)   # 0 — computes on demand
sum(gen)    # Computes rest lazily
```

## 4.6 `collections` Module — Production Must-Knows

```python
from collections import (
    namedtuple, OrderedDict, defaultdict,
    Counter, deque, ChainMap
)

# namedtuple — lightweight, immutable, readable struct
Point = namedtuple('Point', ['x', 'y'])
p = Point(1, 2)
print(p.x, p.y)       # Attribute access
x, y = p              # Still unpackable
p._asdict()           # Returns OrderedDict
p._replace(x=10)      # Returns new namedtuple

# dataclasses (Python 3.7+) — more powerful alternative
from dataclasses import dataclass, field
@dataclass(frozen=True, order=True)  # frozen=immutable, order=comparison operators
class Point:
    x: float
    y: float
    z: float = 0.0  # Default value
    metadata: dict = field(default_factory=dict)  # Mutable default

# deque — O(1) append/pop from BOTH ends (lists are O(n) from front)
dq = deque([1, 2, 3], maxlen=5)
dq.appendleft(0)    # O(1)!
dq.popleft()        # O(1)!
dq.rotate(2)        # Rotate right by 2

# OrderedDict — still useful for move_to_end()
od = OrderedDict()
od.move_to_end('key')           # Move to end
od.move_to_end('key', last=False)  # Move to beginning

# ChainMap — combines multiple dicts, searches in order
import os
config = ChainMap(user_config, default_config, os.environ)
```

---

# 05 — MODULES & PACKAGES

## 5.1 Import System — Under the Hood

When you write `import foo`:

1. Python checks `sys.modules` cache (already imported?)
2. If not, finds the module using **finders** (in `sys.meta_path`)
3. Loads it using **loaders**
4. Executes the module's code
5. Stores result in `sys.modules['foo']`

```python
import sys
# sys.modules is a cache of all imported modules
print('json' in sys.modules)  # True if json was imported anywhere

# Modules are only executed ONCE — subsequent imports return cached version
# This is why module-level code runs once (e.g., database connections, config loading)

# import foo.bar.baz
# Imports foo, then foo.bar, then foo.bar.baz
# Each is executed once and cached

# from foo import bar
# Imports foo, then binds 'bar' in current namespace
# Does NOT avoid executing foo's module code!
```

## 5.2 Module Search Path

```python
# Python looks for modules in:
# 1. sys.modules (cache)
# 2. Built-in modules (sys.builtin_module_names)
# 3. Frozen modules
# 4. sys.path:
#    a. Script directory (or '' for interactive)
#    b. PYTHONPATH env variable directories
#    c. Site-packages (installed packages)

import sys
print(sys.path)  # Shows the full search path

# Add to path at runtime (not recommended for production)
sys.path.insert(0, '/my/custom/path')
```

## 5.3 Packages and `__init__.py`

```
mypackage/
├── __init__.py        # Makes it a package; controls what's exported
├── module_a.py
├── module_b.py
└── subpackage/
    ├── __init__.py
    └── module_c.py
```

```python
# __init__.py controls the package's public API
# mypackage/__init__.py
from .module_a import ClassA, function_a   # Relative import
from .module_b import ClassB
from . import subpackage

__all__ = ['ClassA', 'ClassB', 'function_a']  # Controls 'from pkg import *'

# Relative imports only work inside packages
from . import sibling       # Same package
from .. import parent       # Parent package
from ..other import thing   # Sibling of parent
```

## 5.4 Virtual Environments — Under the Hood

A virtual environment is a **directory tree** containing:

- A copy (or symlink) of a Python interpreter
- A `site-packages` directory for installed packages
- Activation scripts that modify `PATH` and `PYTHONPATH`

```bash
# Creating and using virtual environments
python -m venv venv               # Creates ./venv/
source venv/bin/activate          # Unix/Mac
venv\Scripts\activate.bat         # Windows

# Activation modifies:
# - PATH (prepends venv/bin)
# - VIRTUAL_ENV env variable
# - PS1 (prompt prefix)

# Modern tooling
pip install package-name
pip freeze > requirements.txt
pip install -r requirements.txt

# Dependency management (production)
# poetry / pipenv are preferred over raw pip
poetry add requests
poetry install  # Installs from pyproject.toml with exact versions (poetry.lock)
```

## 5.5 `__all__` and Import Control

```python
# module.py
__all__ = ['PublicClass', 'public_function']  # Only these are exported with 'import *'
# Does NOT prevent direct import: 'from module import _private' still works

def public_function(): pass
def _private_function(): pass  # Convention: single underscore = internal
class PublicClass: pass
class _InternalClass: pass
```

---

# 06 — OBJECT-ORIENTED PROGRAMMING

## 6.1 Classes — Under the Hood

A **class** is itself an object — an instance of `type` (or a metaclass).

```python
class Dog:
    species = "Canis lupus familiaris"  # Class attribute — shared
    
    def __init__(self, name, breed):
        self.name = name      # Instance attribute — per object
        self.breed = breed

# What Python creates:
# 1. A new type object (Dog)
# 2. Dog.__dict__ contains: {'species': ..., '__init__': ..., ...}
# 3. Instances have their own __dict__: {'name': ..., 'breed': ...}

d = Dog("Rex", "Lab")
print(d.__dict__)        # {'name': 'Rex', 'breed': 'Lab'}
print(Dog.__dict__)      # {'species': '...', '__init__': <function>, ...}
print(d.__class__)       # <class '__main__.Dog'>
print(type(Dog))         # <class 'type'>
```

## 6.2 Attribute Lookup — MRO and Descriptor Protocol

When you access `obj.attr`, Python follows:

1. **Data descriptor** from type (has `__set__` or `__delete__`)
2. **Instance `__dict__`**
3. **Non-data descriptor** or class attribute from type/MRO

```python
# Method Resolution Order (MRO) — C3 linearization
class A:
    def method(self): return "A"

class B(A):
    def method(self): return "B"

class C(A):
    def method(self): return "C"

class D(B, C):
    pass

print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)
print(D().method())  # "B" — follows MRO left to right
```

## 6.3 Dunder Methods — The Full Picture

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    # String representations
    def __repr__(self): return f"Vector({self.x}, {self.y})"  # Developer-facing
    def __str__(self): return f"({self.x}, {self.y})"         # User-facing
    
    # Arithmetic operators
    def __add__(self, other): return Vector(self.x+other.x, self.y+other.y)
    def __mul__(self, scalar): return Vector(self.x*scalar, self.y*scalar)
    def __rmul__(self, scalar): return self.__mul__(scalar)  # 3 * v
    
    # Comparison
    def __eq__(self, other): return self.x == other.x and self.y == other.y
    def __lt__(self, other): return abs(self) < abs(other)
    
    # Container protocol
    def __len__(self): return 2
    def __getitem__(self, index): return (self.x, self.y)[index]
    def __iter__(self): yield self.x; yield self.y
    
    # Truthiness
    def __bool__(self): return self.x != 0 or self.y != 0
    
    # Hashability (if __eq__ is defined, __hash__ is set to None unless defined)
    def __hash__(self): return hash((self.x, self.y))
    
    # Context manager
    def __enter__(self): return self
    def __exit__(self, exc_type, exc_val, exc_tb): return False
    
    # Callable
    def __call__(self, *args): return Vector(self.x*2, self.y*2)
```

## 6.4 Properties — Descriptor Protocol

```python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius    # Note: _celsius, not celsius
    
    @property
    def celsius(self):
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero!")
        self._celsius = value
    
    @celsius.deleter
    def celsius(self):
        del self._celsius
    
    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self.celsius = (value - 32) * 5/9

# Properties are descriptors — instances of property class
# They intercept attribute access via __get__, __set__, __delete__
```

## 6.5 Inheritance — Deep Dive

```python
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        raise NotImplementedError("Subclasses must implement speak()")

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)    # ALWAYS call super().__init__() first
        self.breed = breed
    
    def speak(self):
        return "Woof!"

# Multiple inheritance and cooperative super()
class A:
    def method(self):
        print("A")
        super().method()  # Cooperative!

class B(A):
    def method(self):
        print("B")
        super().method()

class C(A):
    def method(self):
        print("C")
        super().method()

class D(B, C):
    def method(self):
        print("D")
        super().method()

D().method()  # D, B, C, A — follows MRO!
# super() doesn't call the PARENT — it calls the NEXT in MRO
```

## 6.6 Abstract Base Classes

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        """Calculate area."""
        pass
    
    @abstractmethod
    def perimeter(self) -> float:
        pass
    
    def describe(self):  # Concrete method in abstract class
        return f"Area: {self.area()}, Perimeter: {self.perimeter()}"

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    
    def area(self):
        import math
        return math.pi * self.radius**2
    
    def perimeter(self):
        import math
        return 2 * math.pi * self.radius

# Shape()  # TypeError! Can't instantiate abstract class
# Circle()  # Works — implements all abstract methods
```

## 6.7 Class Methods, Static Methods, and Instance Methods

```python
class MyClass:
    class_var = 0
    
    def __init__(self, value):
        self.value = value
    
    def instance_method(self):  # Receives instance (self)
        return self.value
    
    @classmethod
    def class_method(cls):      # Receives CLASS (cls), not instance
        return cls.class_var
    
    @classmethod
    def from_string(cls, s):    # Factory pattern — alternative constructor
        return cls(int(s))
    
    @staticmethod
    def static_method(x, y):    # No implicit first argument — plain function
        return x + y

# Use cases:
obj = MyClass(42)
MyClass.class_method()       # Can call on class or instance
MyClass.static_method(1, 2)  # Can call on class or instance
obj.from_string("100")       # Creates new MyClass(100) with correct type
```

## 6.8 Encapsulation Conventions

```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance           # Protected: convention, don't use outside class
        self.__transactions = []          # Private: name-mangled to _BankAccount__transactions
    
    def deposit(self, amount):
        if amount > 0:
            self._balance += amount
            self.__transactions.append(('deposit', amount))

# Name mangling:
acc = BankAccount(100)
# acc.__transactions    # AttributeError!
# acc._BankAccount__transactions  # Works, but you're being naughty
```

## 6.9 Iterators and Generators

```python
# Iterator Protocol: __iter__ + __next__
class CountUp:
    def __init__(self, start, end):
        self.current = start
        self.end = end
    
    def __iter__(self):
        return self  # Object is its own iterator
    
    def __next__(self):
        if self.current > self.end:
            raise StopIteration
        value = self.current
        self.current += 1
        return value

# Generator — syntactic sugar for iterators
def count_up(start, end):
    current = start
    while current <= end:
        yield current     # Suspends execution, returns value
        current += 1      # Resumes from here on next()

# Generator internals: each yield suspends the frame
# The generator object holds the frame: locals, instruction pointer, stack
gen = count_up(1, 5)
print(gen.__next__())   # 1
next(gen)               # 2
# ...etc
```

---

# 07 — FILE & EXCEPTION HANDLING

## 7.1 File I/O — Under the Hood

```python
# Always use context managers for files — guarantees close even on exception
with open('file.txt', 'r', encoding='utf-8') as f:
    content = f.read()       # Entire file as string
    lines = f.readlines()    # List of lines (includes \n)
    line = f.readline()      # One line at a time

# Memory-efficient: iterate line by line (lazy)
with open('large_file.txt') as f:
    for line in f:           # f is an iterator — reads one line per iteration
        process(line)

# Writing modes
with open('output.txt', 'w') as f:    # Truncate and write
    f.write("Hello\n")

with open('output.txt', 'a') as f:    # Append
    f.write("World\n")

with open('data.bin', 'wb') as f:     # Binary write
    f.write(b'\x00\x01\x02')

# File positions
with open('file.txt') as f:
    f.seek(10)           # Move to byte 10
    f.tell()             # Current position
    f.read(5)            # Read 5 bytes from current position
```

## 7.2 JSON Handling

```python
import json

# Serialization
data = {'name': 'Alice', 'scores': [95, 87, 92], 'active': True}
json_str = json.dumps(data, indent=2, sort_keys=True)
json.dump(data, file_obj)   # Write directly to file

# Deserialization
data = json.loads(json_str)
data = json.load(file_obj)   # Read from file

# Custom serialization
class DateEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, datetime):
            return obj.isoformat()
        return super().default(obj)

json.dumps(obj, cls=DateEncoder)

# Custom deserialization
def decode_date(dct):
    if 'date' in dct:
        dct['date'] = datetime.fromisoformat(dct['date'])
    return dct

json.loads(json_str, object_hook=decode_date)
```

## 7.3 Exception Handling — Under the Hood

Python exceptions are **objects** — instances of classes in the exception hierarchy.

```
BaseException
├── SystemExit
├── KeyboardInterrupt
├── GeneratorExit
└── Exception
    ├── ArithmeticError
    │   ├── ZeroDivisionError
    │   └── OverflowError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── TypeError
    ├── ValueError
    ├── OSError (IOError, EnvironmentError)
    │   ├── FileNotFoundError
    │   ├── PermissionError
    │   └── ConnectionError
    ├── RuntimeError
    │   ├── RecursionError
    │   └── NotImplementedError
    └── StopIteration
```

```python
try:
    risky_operation()
except (TypeError, ValueError) as e:   # Catch multiple exception types
    handle_type_or_value_error(e)
except Exception as e:                  # Catch any Exception subclass
    log_error(e)
    raise                               # Re-raise the SAME exception
    raise RuntimeError("Failed") from e # Chained exception (sets __cause__)
else:
    # Runs only if NO exception was raised
    mark_success()
finally:
    # ALWAYS runs — cleanup code
    # Even if return was called in try/except!
    cleanup_resources()
```

**Exception Chaining:**

```python
try:
    connect_to_db()
except ConnectionError as e:
    raise RuntimeError("Database unavailable") from e
    # Sets __cause__, prints "The above exception was the direct cause of..."

try:
    ...
except Exception:
    raise RuntimeError("Something failed")  # Without 'from' — implicit chaining
    # Sets __context__, prints "During handling of the above exception..."

raise RuntimeError("Fresh error") from None  # Suppresses chaining
```

## 7.4 Custom Exceptions — Best Practices

```python
class AppError(Exception):
    """Base exception for the application."""
    pass

class ValidationError(AppError):
    """Raised when input validation fails."""
    def __init__(self, field, value, message):
        self.field = field
        self.value = value
        super().__init__(f"Validation failed for '{field}': {message}")

class DatabaseError(AppError):
    """Raised for database-related errors."""
    def __init__(self, operation, message, original_error=None):
        self.operation = operation
        super().__init__(f"DB error during {operation}: {message}")
        if original_error:
            self.__cause__ = original_error

# Usage
try:
    if not isinstance(age, int):
        raise ValidationError("age", age, "must be an integer")
except ValidationError as e:
    print(f"Field: {e.field}, Value: {e.value}")
```

---

# 08 — ADVANCED TOPICS

## 8.1 Generators — Deep Dive

Generators are **lazy, resumable functions** that implement the iterator protocol automatically.

```python
# Generator function — contains 'yield'
def fibonacci():
    a, b = 0, 1
    while True:              # Infinite generator!
        yield a
        a, b = b, a + b

fib = fibonacci()
first_10 = [next(fib) for _ in range(10)]

# Generator expression (like list comprehension but lazy)
gen = (x**2 for x in range(1_000_000))  # NO memory allocated yet
sum(gen)    # Computes lazily, uses O(1) memory

# yield from — delegate to sub-generator
def chain(*iterables):
    for it in iterables:
        yield from it   # Equivalent to: for item in it: yield item

# send() — two-way communication with generator
def accumulator():
    total = 0
    while True:
        value = yield total  # yield sends current total, receives next value
        if value is None:
            break
        total += value

acc = accumulator()
next(acc)          # Prime the generator (run to first yield)
acc.send(10)       # 10 — sends 10, gets back 10
acc.send(20)       # 30 — sends 20, gets back 30
acc.send(5)        # 35

# throw() and close()
gen.throw(ValueError, "Something went wrong")  # Raise exception inside generator
gen.close()  # Raises GeneratorExit inside generator (triggers finally blocks)
```

## 8.2 Context Managers

```python
# Class-based context manager
class DatabaseConnection:
    def __init__(self, url):
        self.url = url
        self.conn = None
    
    def __enter__(self):
        self.conn = create_connection(self.url)
        return self.conn    # What 'as' variable receives
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.conn:
            if exc_type:
                self.conn.rollback()
            else:
                self.conn.commit()
            self.conn.close()
        return False  # False/None = don't suppress exceptions
        # Return True to suppress the exception!

# Generator-based context manager (contextlib)
from contextlib import contextmanager

@contextmanager
def timer_context(label):
    import time
    start = time.perf_counter()
    try:
        yield   # Code inside 'with' block runs here
    finally:
        elapsed = time.perf_counter() - start
        print(f"{label}: {elapsed:.4f}s")

with timer_context("my operation"):
    expensive_operation()

# contextlib.suppress — suppress specific exceptions
from contextlib import suppress
with suppress(FileNotFoundError):
    os.remove('maybe_exists.txt')  # No error if file doesn't exist

# contextlib.ExitStack — dynamic number of context managers
from contextlib import ExitStack
with ExitStack() as stack:
    files = [stack.enter_context(open(f)) for f in filenames]
    # All files guaranteed to be closed
```

## 8.3 Type Hints — Production Usage

```python
from typing import (
    Optional, Union, List, Dict, Tuple, Set,
    Callable, Any, TypeVar, Generic,
    Protocol, runtime_checkable
)
# Python 3.10+: use built-in list, dict, tuple, set directly

T = TypeVar('T')

# Optional is just Union[X, None]
def find(items: list[T], pred: Callable[[T], bool]) -> T | None:
    for item in items:
        if pred(item):
            return item
    return None

# Protocol — structural subtyping (duck typing with types)
@runtime_checkable
class Drawable(Protocol):
    def draw(self) -> None: ...

class Circle:
    def draw(self) -> None:
        print("Drawing circle")

def render(obj: Drawable) -> None:
    obj.draw()

render(Circle())  # Works! Circle satisfies Drawable protocol
isinstance(Circle(), Drawable)  # True (with @runtime_checkable)

# Generic class
class Stack(Generic[T]):
    def __init__(self) -> None:
        self._items: list[T] = []
    
    def push(self, item: T) -> None:
        self._items.append(item)
    
    def pop(self) -> T:
        return self._items.pop()

int_stack: Stack[int] = Stack()

# TypedDict — typed dictionaries
from typing import TypedDict
class UserDict(TypedDict):
    name: str
    age: int
    email: str

# Literal types
from typing import Literal
def set_direction(d: Literal["north", "south", "east", "west"]) -> None: ...

# ParamSpec and Concatenate (Python 3.10+)
from typing import ParamSpec, Concatenate
P = ParamSpec('P')
def with_logging(func: Callable[P, T]) -> Callable[P, T]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> T:
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper
```

## 8.4 Concurrency — Threading, Multiprocessing, and Asyncio

### The GIL — Global Interpreter Lock

```
THE GIL IS THE MOST IMPORTANT PYTHON CONCEPT FOR SENIOR INTERVIEWS.

The GIL is a mutex that prevents multiple threads from executing Python
bytecode simultaneously. Only ONE thread runs Python code at a time.

WHY IT EXISTS:
- CPython's memory management (reference counting) is NOT thread-safe
- The GIL makes it safe by serializing access to Python objects

IMPLICATIONS:
- CPU-bound tasks: threading gives NO speedup (sometimes slower due to contention)
- I/O-bound tasks: threading HELPS because threads release GIL during I/O
- Multiprocessing: bypasses GIL entirely (separate Python processes)
- C extensions: can release GIL during computation (numpy, etc.)

GIL IS BEING REMOVED: Python 3.13+ has experimental "no-GIL" build (PEP 703)
```

```python
import threading
import multiprocessing
import asyncio

# Threading — good for I/O bound (network, file, DB)
def fetch_url(url, results, index):
    import urllib.request
    with urllib.request.urlopen(url) as response:
        results[index] = response.read()

urls = ['http://example.com', 'http://example.org']
threads = []
results = [None] * len(urls)
for i, url in enumerate(urls):
    t = threading.Thread(target=fetch_url, args=(url, results, i))
    threads.append(t)
    t.start()
for t in threads:
    t.join()

# Thread safety tools
lock = threading.Lock()
rlock = threading.RLock()      # Reentrant lock (same thread can acquire multiple times)
semaphore = threading.Semaphore(5)  # At most 5 concurrent accesses
event = threading.Event()      # Thread signaling
condition = threading.Condition()   # Wait/notify pattern
queue = queue.Queue()          # Thread-safe queue

# Multiprocessing — good for CPU bound
def cpu_task(n):
    return sum(i**2 for i in range(n))

with multiprocessing.Pool(processes=4) as pool:
    results = pool.map(cpu_task, [10**6, 10**6, 10**6, 10**6])
```

### Asyncio — Event Loop Model

```python
import asyncio

# async/await = cooperative multitasking on a SINGLE THREAD
# Coroutines voluntarily yield control (at 'await' points)

async def fetch(url: str) -> str:
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.text()

async def main():
    # Sequential (slow)
    r1 = await fetch("https://api.example.com/1")
    r2 = await fetch("https://api.example.com/2")
    
    # Concurrent (fast) — both start simultaneously
    r1, r2 = await asyncio.gather(
        fetch("https://api.example.com/1"),
        fetch("https://api.example.com/2"),
    )
    
    # With error handling
    results = await asyncio.gather(*[fetch(u) for u in urls], return_exceptions=True)
    
    # Timeout
    try:
        result = await asyncio.wait_for(fetch(url), timeout=5.0)
    except asyncio.TimeoutError:
        print("Took too long!")

asyncio.run(main())

# Async generators
async def arange(n):
    for i in range(n):
        await asyncio.sleep(0)  # Yield control
        yield i

# Async context manager
class AsyncDB:
    async def __aenter__(self):
        self.conn = await create_async_connection()
        return self.conn
    
    async def __aexit__(self, *args):
        await self.conn.close()

async with AsyncDB() as db:
    await db.execute("SELECT * FROM users")
```

## 8.5 Performance — Profiling and Optimization

```python
# Profiling tools
import cProfile
import pstats

cProfile.run('expensive_function()', 'output.prof')
stats = pstats.Stats('output.prof')
stats.sort_stats('cumulative')
stats.print_stats(20)

# Line profiler (pip install line_profiler)
# @profile decorator — shows per-line time

# timeit — accurate microbenchmarking
import timeit
timeit.timeit('"-".join(str(n) for n in range(100))', number=10000)

# Memory profiling (pip install memory_profiler)
from memory_profiler import profile
@profile
def my_function():
    ...

# Performance tips
# 1. List comprehensions > for loops (faster bytecode, no .append() calls)
# 2. Local variables > global (LOAD_FAST vs LOAD_GLOBAL bytecode)
# 3. In-place operations where possible
# 4. Use slots for memory-heavy classes

class OptimizedPoint:
    __slots__ = ['x', 'y']   # Replaces __dict__ with fixed array
    def __init__(self, x, y):
        self.x = x
        self.y = y
# __slots__ saves ~50% memory for classes with many instances

# 5. numpy for numeric computation
import numpy as np
arr = np.array([1,2,3,4,5])
result = arr * 2    # Vectorized — runs in C, not Python loop

# 6. functools.lru_cache
from functools import lru_cache
@lru_cache(maxsize=128)
def expensive(n):
    ...
expensive.cache_info()   # hits, misses, maxsize, currsize
expensive.cache_clear()

# 7. Use generators for large data
# Instead of: [process(x) for x in big_list]  # O(n) memory
# Use:        (process(x) for x in big_list)  # O(1) memory
```

---

# MASTER INTERVIEW Q&A BANK

---

## SECTION 1 — BASICS & MEMORY MODEL

**Q1: What is the difference between `is` and `==`?**

> `==` checks **value equality** (calls `__eq__`). `is` checks **identity** — whether both variables point to the _same object in memory_ (compares `id()`). Two objects can be equal (`==`) but not identical (`is`).
> 
> ```python
> a = [1, 2, 3]
> b = [1, 2, 3]
> a == b  # True
> a is b  # False — different objects
> ```

---

**Q2: Why does `x = 256; y = 256; x is y` return `True` but `x = 257; y = 257; x is y` returns `False`?**

> CPython **interns (caches) small integers from -5 to 256**. When you create `x = 256`, Python returns the already-existing `256` object from the cache. For `257`, a new integer object is created each time, so they're different objects. This is a CPython implementation detail, not a language guarantee.

---

**Q3: What is the output? Why?**

```python
def f(x=[]):
    x.append(1)
    return x

print(f())
print(f())
print(f())
```

> Output: `[1]`, `[1, 1]`, `[1, 1, 1]`
> 
> Default arguments are evaluated **once when the function is defined**, not each time it's called. The list `[]` is created once and shared across all calls. This is a classic Python gotcha. Fix: use `None` as default and create the list inside the function.

---

**Q4: What does CPython use for memory management?**

> CPython uses **reference counting** as the primary mechanism. Every object has a `ob_refcnt` field. When it drops to zero, the object is immediately deallocated. To handle **reference cycles** (e.g., `a.ref = b; b.ref = a`), CPython also has a **cyclic garbage collector** (`gc` module) that runs periodically to detect and clean up circular references.

---

## SECTION 2 — CONTROL FLOW & FUNCTIONS

**Q5: What is the output?**

```python
funcs = []
for i in range(5):
    funcs.append(lambda: i)
print([f() for f in funcs])
```

> Output: `[4, 4, 4, 4, 4]`
> 
> All lambdas capture the _variable_ `i`, not its value at creation time (late binding). When called, `i` is already 4 (the final value after the loop). Fix: `lambda i=i: i` to capture the _current value_ at creation time.

---

**Q6: What does `functools.wraps` do and why is it important?**

> `@functools.wraps(func)` copies `__name__`, `__doc__`, `__module__`, `__qualname__`, `__annotations__`, and `__dict__` from the wrapped function to the wrapper. Without it, your decorator breaks introspection — the function appears to be the wrapper, not the original. This matters for logging, debugging, Sphinx documentation, and frameworks that inspect function metadata.

---

**Q7: Explain the difference between `*args` and `**kwargs`. When would you use each?**

> `*args` collects extra **positional** arguments into a tuple. `**kwargs` collects extra **keyword** arguments into a dict. Use `*args` when a function should accept variable numbers of positional inputs (e.g., `print`, `max`). Use `**kwargs` for configurable options/settings passed by name. Together they enable fully flexible function signatures, commonly used in decorators to forward all arguments transparently.

---

**Q8: What is the LEGB rule? Give an example where a `nonlocal` is needed.**

> LEGB: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in. Python searches in this order when resolving a name.
> 
> `nonlocal` is needed when an inner function wants to _modify_ a variable in its enclosing scope (not just read it):
> 
> ```python
> def counter():
>     count = 0
>     def increment():
>         nonlocal count   # Without this, count += 1 would raise UnboundLocalError
>         count += 1
>         return count
>     return increment
> ```

---

## SECTION 3 — DATA STRUCTURES

**Q9: When would you use a `deque` over a `list`? What's the time complexity difference?**

> Use `deque` when you need **O(1) append/pop from both ends**. `list.append()` and `list.pop()` at the _end_ are O(1) amortized, but `list.insert(0, x)` and `list.pop(0)` are O(n) because all elements must shift. `deque.appendleft()` and `deque.popleft()` are always O(1). Use `deque` for queues/BFS, sliding window algorithms, or undo/redo stacks.

---

**Q10: How does Python's dict handle hash collisions?**

> CPython dicts use **open addressing with probing**. When two keys hash to the same slot, Python probes for the next open slot using a pseudo-random probe sequence (not just +1). This avoids clustering. In Python 3.6+, the hash table is split into a compact indices array and a separate entries array, which preserves insertion order while maintaining O(1) average access.

---

**Q11: What is the difference between a shallow copy and a deep copy?**

> A **shallow copy** creates a new container but keeps references to the _same inner objects_. A **deep copy** recursively copies all objects, creating fully independent copies.
> 
> ```python
> import copy
> original = [[1, 2], [3, 4]]
> shallow = copy.copy(original)   # or original[:]
> deep = copy.deepcopy(original)
> 
> original[0].append(99)
> print(shallow[0])  # [1, 2, 99] — affected!
> print(deep[0])     # [1, 2] — unaffected
> ```

---

**Q12: Why can't you use a list as a dict key but you can use a tuple?**

> Dict keys must be **hashable** — they must implement `__hash__`. Lists are mutable, so their hash value would change if the list changed, breaking the hash table invariant. Python sets `list.__hash__ = None` to make them explicitly unhashable.
> 
> Tuples are immutable, so their hash is stable. However, a tuple containing a list is also unhashable: `hash((1, [2, 3]))` raises `TypeError`.

---

## SECTION 4 — OOP

**Q13: What is the difference between `__str__` and `__repr__`? Which one does `print()` use?**

> `__repr__` is the **developer representation** — should be unambiguous, ideally eval()-able to recreate the object. `__str__` is the **user-friendly string** — readable and concise.
> 
> `print()` calls `__str__`. If `__str__` is not defined, Python falls back to `__repr__`. The interactive shell uses `__repr__`. Containers (list, dict) use `__repr__` for their elements.
> 
> Rule: Always define `__repr__`. Define `__str__` only if you want a different display for end users.

---

**Q14: Explain MRO and the diamond problem.**

> MRO (Method Resolution Order) defines the order in which Python searches base classes for attributes/methods. Python uses **C3 linearization** algorithm, which ensures consistent, predictable ordering.
> 
> The diamond problem: D inherits from B and C, both inherit from A. Without MRO, it's ambiguous which `A` method to use. Python's C3 ensures `D → B → C → A`, resolving the ambiguity. `super()` in cooperative multiple inheritance follows the MRO, not necessarily the direct parent.

---

**Q15: What happens when you define `__eq__` without `__hash__`?**

> Python automatically sets `__hash__ = None`, making the object **unhashable**. This means it can't be used as a dict key or in a set. This is intentional: if two objects are equal (`==`), they must have the same hash. If you define `__eq__` but not `__hash__`, Python can't guarantee this, so it makes the object unhashable to be safe. To fix: define both `__eq__` and `__hash__`, or use `@dataclass(frozen=True)` which does both.

---

**Q16: What is the descriptor protocol? Give an example.**

> A descriptor is any object that defines `__get__`, `__set__`, or `__delete__`. When a descriptor is a class attribute, Python calls these methods instead of returning the object directly.
> 
> `property`, `classmethod`, `staticmethod`, and functions themselves are all descriptors. Functions become bound methods through the descriptor protocol: `Dog.speak.__get__(dog_instance, Dog)` returns a bound method.
> 
> This is how `@property` works — it creates a descriptor that intercepts attribute access and calls your getter/setter/deleter functions.

---

## SECTION 5 — EXCEPTIONS & FILES

**Q17: What's the difference between `raise`, `raise e`, and `raise ... from e`?**

> - `raise` — re-raises the **current** exception (preserves original traceback)
> - `raise e` — raises `e`, but **resets the traceback** to the current line (you lose the original)
> - `raise RuntimeError("msg") from e` — **chains exceptions**: sets `__cause__`, shows "The above exception was the direct cause..."
> - `raise RuntimeError("msg") from None` — suppresses exception chaining entirely
> 
> Always use bare `raise` in except blocks when re-raising; use `from e` when wrapping in a higher-level exception.

---

**Q18: Will the `finally` block run if a `return` statement is in the `try` block?**

> **Yes.** `finally` **always** runs, even if `try` has a `return`, `break`, or `continue`. However, if `finally` also has a `return`, it **overrides** the `try`'s return value:
> 
> ```python
> def f():
>     try:
>         return 1
>     finally:
>         return 2   # This overrides — f() returns 2!
> ```
> 
> This is usually a bug — avoid `return` in `finally`.

---

## SECTION 6 — ADVANCED TOPICS

**Q19: Explain the GIL. When does threading help and when does it not?**

> The **GIL (Global Interpreter Lock)** is a mutex in CPython that ensures only one thread executes Python bytecode at a time. It exists because CPython's reference counting is not thread-safe.
> 
> **Threading HELPS** for I/O-bound tasks (network, disk, database) because threads release the GIL while waiting for I/O.
> 
> **Threading does NOT help** for CPU-bound tasks (computation) because only one thread runs at a time — adding threads may even slow things down due to lock contention.
> 
> **Solution for CPU-bound**: Use `multiprocessing` (separate processes, each with their own GIL) or `concurrent.futures.ProcessPoolExecutor`. For I/O-bound at scale: `asyncio` is more efficient than threading.

---

**Q20: What is the difference between a generator and a regular function? What are the memory implications?**

> A regular function runs to completion and returns a single value. A **generator function** contains `yield` and returns a **generator object**. Execution is _suspended_ at each `yield` and _resumed_ on the next `next()` call.
> 
> Memory: a list comprehension `[x**2 for x in range(1M)]` allocates 1M elements in memory at once. A generator expression `(x**2 for x in range(1M))` produces values one at a time — O(1) memory regardless of size.
> 
> Generators are ideal for large data pipelines, streaming processing, and infinite sequences.

---

**Q21: What does `asyncio.gather()` do vs `asyncio.wait()`?**

> `asyncio.gather(*coros)`: runs coroutines **concurrently**, returns results **in the same order as input**, raises immediately if any coroutine raises (unless `return_exceptions=True`).
> 
> `asyncio.wait(tasks, return_when=...)`: more control — can wait for FIRST_COMPLETED, FIRST_EXCEPTION, or ALL_COMPLETED. Returns two sets: `(done, pending)`. Doesn't cancel pending tasks automatically. Use `gather` for most cases; `wait` when you need fine-grained control over partial completion.

---

**Q22: Explain `__slots__`. When should you use it and what are the tradeoffs?**

> `__slots__` replaces the per-instance `__dict__` with a fixed-size array of pointers. Benefits: significantly lower memory usage (no dict overhead per instance) and slightly faster attribute access.
> 
> Tradeoffs: you can't add arbitrary attributes, no `__dict__` by default (breaks some introspection/pickling), and subclassing requires careful handling.
> 
> Use when: you have **millions of small instances** (e.g., game entities, data records) and memory is a concern.

---

**Q23: What is a metaclass? When would you use one?**

> A **metaclass** is the class of a class — it controls how classes are created. `type` is the default metaclass. When Python processes `class Foo(Base): ...`, it calls `type('Foo', (Base,), {'method': ..., ...})`.
> 
> Custom metaclasses intercept class creation: you can add/modify class attributes, enforce conventions (e.g., require all methods to have docstrings), auto-register subclasses, or implement singletons.
> 
> ```python
> class SingletonMeta(type):
>     _instances = {}
>     def __call__(cls, *args, **kwargs):
>         if cls not in cls._instances:
>             cls._instances[cls] = super().__call__(*args, **kwargs)
>         return cls._instances[cls]
> 
> class Database(metaclass=SingletonMeta):
>     pass
> ```
> 
> In modern Python, `__init_subclass__` and class decorators handle many metaclass use cases more simply.

---

**Q24: What happens when you `pickle` an object? What can't be pickled?**

> `pickle` serializes Python objects to bytes by encoding the object's type and state. On deserialization, it reconstructs the object by importing the type and restoring state.
> 
> **Cannot be pickled**: lambda functions, nested functions, open file handles, database connections, locks, generators in-progress, and objects with unserializable C extensions.
> 
> **Security warning**: Never unpickle data from untrusted sources — pickle can execute arbitrary code during deserialization (`__reduce__`).

---

**Q25: What is the difference between `threading.Lock` and `threading.RLock`?**

> A regular `Lock` can only be acquired **once per thread**. If the same thread tries to acquire it again (before releasing), it **deadlocks**.
> 
> An `RLock` (Reentrant Lock) can be acquired **multiple times by the same thread**. It keeps a counter of how many times it's been acquired; it's only released when the counter reaches zero. Use `RLock` in recursive functions or when the same thread may call a function that also acquires the lock.

---

## BONUS — TRICKY ONE-LINERS

```python
# Q: What does this print?
x = 1
print(x := x + 1, x)   # 2 2 — walrus operator assigns AND returns

# Q: What's the output?
print(bool(""), bool(" "), bool("False"))   # False, True, True

# Q: What does this return?
def f():
    return (i for i in range(10))
g = f()
list(g)   # [0,1,...,9]
list(g)   # [] — generators are exhausted after one pass!

# Q: Is this thread-safe?
d = {}
d[key] = d.get(key, 0) + 1   # NOT atomic! read-modify-write can race
# Use: collections.Counter or threading.Lock

# Q: What's the output?
a = b = []
a.append(1)
print(b)   # [1] — a and b point to THE SAME list

a = []
b = []
a.append(1)
print(b)   # [] — different lists
```

---

## QUICK REFERENCE: COMPLEXITY CHEATSHEET

|Structure|Access|Search|Insert|Delete|
|---|---|---|---|---|
|list|O(1)|O(n)|O(n)|O(n)|
|list (end)|O(1)|—|O(1)*|O(1)|
|deque (ends)|O(n)|O(n)|O(1)|O(1)|
|dict|O(1)*|O(1)*|O(1)*|O(1)*|
|set|—|O(1)*|O(1)*|O(1)*|
|heapq|O(1) min|—|O(log n)|O(log n)|

> *amortized or average case

---

_Good luck at your EPAM conversion interview! You've got this. 🚀_