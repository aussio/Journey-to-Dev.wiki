## Writing Better Functions
I watched a really good talk on writing solid functions in Python here: https://www.youtube.com/watch?v=WjJUPxKB164

I would like to place notes about it here. It was really insightful and descriptive around how to be more intentional in writing your functions well.

### Pointers in Python
I watched another really good talk here going over how Python treats pointers in its assignments and how it treats mutable and immutible types differently with pointers: https://www.youtube.com/watch?v=\_AEJHKGk9ns

I'll fill out my notes here with the highlights of that talk.

### VirtualEnv

### Generators
Generators are a specific type of function that is meant to **generate** a series of values after repeated calls. The key word for a generator is the `yeild` statement. `yeild` is the same as `return` except that the function remembers where it left off from the previous time it was called, picking back up from the `yeild` statement when it is called again.

**Example:**
Here's a little function that yeilds the next prime number in a sequence starting at "number":

```
def get_primes(number):
    while True:
        if is_prime(number):
            yield number
        number += 1
```

The first time through, the function starts at the top like a normal function and gives a value (and control) back to the called at the `yeild` statement. However, when the function is called *again*, it leaves off where it left off, including all internal state. So if we initially called the function with `get_primes(3)`, then the function would pick back up on the next line and `number` would ***still be*** 3.

```
def get_primes(number):
    while True:
        if is_prime(number):
            yield number
        number += 1 # <<<<<<<<<< number is 3, incremented to 4
```

The function would then continue as normal, with the `while` loop continuing back at the top and running through again until the next `yeild` statement.

Generators really clicked for me after reading this article: https://www.jeffknupp.com/blog/2013/04/07/improve-your-python-yield-and-generators-explained/. The author goes into great detail around what generators are, how to use them, how *not* to use them, and why we should even care.

### Decorators
This looks like it will be a good article: http://thecodeship.com/patterns/guide-to-python-function-decorators/. I haven't read it yet though.

### Lambda

### Comprehensions

### Context Managers

---

If Python is going to become my main tool (which I fancy it being such), then I want to become natively fluent. As I get going on my journey, I would like to go through the checklist below from the [Python Standard Library](https://docs.python.org/3/library/index.html), at least for discovery-learning purposes (to know that they exist, such that if I need a thing sort of like one of these things, I'll know that Python already has a thing for me to use).

- [x] 1. Introduction
- [ ] 2. Built-in Functions
- [ ] 3. Built-in Constants
- [ ] 4. Built-in Types
- [ ] 5. Built-in Exceptions
- [ ] 6. Text Processing Services
- [ ] 7. Binary Data Services
- [ ] 8. Data Types
  - [ ] 8.1. datetime — Basic date and time types
  - [ ] 8.2. calendar — General calendar-related functions
  - [x] 8.3. collections — High-performance Container datatypes
  - [ ] 8.4. collections.abc — Abstract Base Classes for Containers
  - [ ] 8.5. heapq — Heap queue algorithm
  - [ ] 8.6. bisect — Array bisection algorithm
  - [ ] 8.7. array — Efficient arrays of numeric values
  - [ ] 8.8. weakref — Weak references
  - [ ] 8.9. types — Dynamic type creation and names for built-in types
  - [ ] 8.10. copy — Shallow and deep copy operations
  - [ ] 8.11. pprint — Data pretty printer
  - [ ] 8.12. reprlib — Alternate repr() implementation
  - [ ] 8.13. enum — Support for enumerations
- [ ] 9. Numeric and Mathematical Modules
- [ ] 10. Functional Programming Modules
- [ ] 11. File and Directory Access
- [ ] 12. Data Persistence
- [ ] 13. Data Compression and Archiving
- [ ] 14. File Formats
- [ ] 15. Cryptographic Services
- [ ] 16. Generic Operating System Services
- [ ] 17. Concurrent Execution
- [ ] 18. Interprocess Communication and Networking
- [ ] 19. Internet Data Handling
- [ ] 20. Structured Markup Processing Tools
- [ ] 21. Internet Protocols and Support
- [ ] 22. Multimedia Services
- [ ] 23. Internationalization
- [ ] 24. Program Frameworks
- [ ] 25. Graphical User Interfaces with Tk
- [ ] 26. Development Tools
- [ ] 27. Debugging and Profiling
- [ ] 28. Software Packaging and Distribution
- [ ] 29. Python Runtime Services
  - [x] 29.8. atexit (at exit) - Exit Handler
- [ ] 30. Custom Python Interpreters
- [ ] 31. Importing Modules
- [ ] 32. Python Language Services
- [ ] 33. Miscellaneous Services
- [ ] 34. MS Windows Specific Services
- [ ] 35. Unix Specific Services
- [ ] 36. Superseded Modules
- [ ] 37. Undocumented Modules

#### 8.3. collections
  - [**namedtuple**](https://docs.python.org/2/library/collections.html#collections.namedtuple) - Tuples with Named Fields
    - `namedtuple(typename, field_names[...])` Returns a new tuple subclass named typename. The new subclass is used to create tuple-like objects that have fields accessible by attribute lookup as well as being indexable and iterable.
      - Example:
        ```
        >>> row = [47, 'ack-grep', 4.321]
        >>> CsvRow = namedtuple('CsvRow', 'host command duration')
        >>> c = CsvRow._make(row)
        >>> c
        CsvRow(host=47, command='ack-grep', duration=4.321)
        >>> c.host, c.command, c.duration
        (47, 'ack-grep', 4.321)
        ```
    - The `field_names` parameter can either take an iterable or a single string, seperating field names by spaces like the example above.
    - `somenamedtuple._make(iterable)` (like used above) takes an already-existant iterable and uses that as the values for each of the defined field_names. Otherwise, you would create a new object like: `c = CsvRow(47, 'ack-grep', 4.321)`.
    - To convert a dictionary to a named tuple, use the double-star-operator:
      - Example:
      ```
      >>> Point = namedtuple('Point', ['x', 'y'])
      >>> d = {'x': 11, 'y': 22}
      >>> Point(**d)
      Point(x=11, y=22)
      ```
  - [**deque**](https://docs.python.org/2/library/collections.html#collections.deque) - A Queue *and* Stack object; double-ended Queue
    - Deques support thread-safe, memory efficient appends and pops from either side of the deque with approximately the same O(1) performance in either direction.
    - Though list objects support similar operations, they are optimized for fast fixed-length operations and incur O(n) memory movement costs for pop(0) and insert(0, v) operations which change both the size and position of the underlying data representation.
    - Deques have an optional **maxlen** parameter to specify how long they may get. Once a bounded length deque is full, when new items are added, a corresponding number of items are discarded from the opposite end. Bounded length deques provide functionality similar to the tail filter in Unix.
    - Has neat methods like `append(x)` & `appendleft(x)` and `pop()` & `popleft()`
  - [**Counter**](https://docs.python.org/2/library/collections.html#collections.Counter) - Counts items in a list and makes a dictionary of the counts
    - A Counter is very straight forward dictionary subclass. It takes a list of hashable objects as its parameter and creates a dictionary where the keys are the hashables and the values are the number of times said hashable appeared in the passed-in list.
    - What makes Counters particularly neat is that they support a large amount of arithmatic operations, so you can combine (add) Counters together, subtract them, or find the intersection or union.
    - You can also convert Counters easily into other base data structures like a normal dictionary, a list (which would give you all unique elements), or use c.items() to get a list of (element, count) pairs.
  - [**OrderedDict**](https://docs.python.org/2/library/collections.html#collections.OrderedDict) - A dictionary that keeps its key order!
    - An OrderedDict keeps its keys in the order that they were inserted. So using sorting in combination with insertion, you can create a sorted dictionary. [The documentation](https://docs.python.org/2/library/collections.html#ordereddict-examples-and-recipes) gives some nice examples of sorting a dictionary by its keys, its values, or something arbitrary using the OrderedDict and `sorted()`'s **key=** parameter.
    - Sorted dictionaries maintain their sort order when entries are deleted. But when new keys are added, the keys are appended to the end and the sort is not maintained.
    - That being said, the documentation gives some neat examples of subclassing the OrderedDict to make it keep things in an order you need.
  - [**defaultdict**](https://docs.python.org/2/library/collections.html#defaultdict-objects) - A dictionary that can have a default value for missing keys
    - The `defaultdict` takes a single argument within its constructor - a callable that returns a value to be the default.
    - That callable can be anything like `int`, `list`, or `string` to create an empty object of that type, or you could use `itertools.repeat()` which can supply any constant value (not just zero). There's an example of this in the docs. :)

#### 29.8. atexit (at exit)
PyMotw article: https://pymotw.com/3/atexit/
Python Docs: https://docs.python.org/3.5/library/atexit.html
The `atexit` (At Exit) module is a small one that allows for you to register functions that should be closed when the program exits.

It has two basic methods: `register` and `unregister`. These do exactly what you would expect in that they allow you to register functions to be called later after the program exits, and allows you to ***un***-register them if you choose. These can be called with the `register()` function directly or with a decorator version. Example:

**atexit_decorator.py:**
```
import atexit


@atexit.register
def all_done():
    print('all_done()')

print('starting main program')
```
**Running the program:**
```
$ python3 atexit_decorator.py

starting main program
all_done()
```

There are a couple of circumstances where the `atexit` functions will *not* end up running. These are:

- The program dies because of a signal (like SIGTERM)
- `os.\_exit()` is invoked directly.
- A fatal error is detected in the interpreter.

If you exit the program with the normal `sys.exit()`, then the `atexit` functions will still be called as normal.
