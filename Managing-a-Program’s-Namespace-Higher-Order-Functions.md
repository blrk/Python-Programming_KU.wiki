### Managing a Program’s Namespace
* how a program’s namespace—that is, the set of its variables and their values—is structured and how you can control it via good design principles.
### Module Variables, Parameters, and Temporary Variables
* refer the following code, run it and see the output, comment the last line of code and run again and see the output. what is your understating?

```python
city = {1: 'Chennai', 2: 'Coimbatore', 3: ' Bangalore'}
  
def fun1(x):
    print("x:",x)
    print("Dict val from fun1:", city.get(2))
    y = 20

fun1(10)
print(y)
```
### Module Variables, Parameters, and Temporary Variables
* Module variables : city, fun1
* Parameter : x
* Temporary Variable : y
* Method Name : get
### Scope
* Python, a name’s scope is the area of program where the variable is accessible
* Loo at the following example
```python
city = {1: 'Chennai', 2: 'Coimbatore', 3: ' Bangalore'}

def fun1(x):
    print("x:",x)
    print("Dict val from fun1:", city.get(2))
    y = 20

fun1(10)
print(y)
```

* Output:
<pre>
(base) blrk@rk-lpc:~/python/fun> python name-var-fun.py 
x: 10
Dict val from fun1: Coimbatore
Traceback (most recent call last):
  File "name-var-fun.py", line 9, in <module>
    print(y)
NameError: name 'y' is not defined
</pre>
* y is not accessible because it is not in the scope
* Let us see one more example 
```python
x = 11

def fun1():
    x = 21
    print("x:",x)

fun1()
```
* Output:
<pre>
(base) blrk@rk-lpc:~/python/fun> python scope.py 
x: 21
</pre>
### Lifetime
* The concept of lifetime explains the existence of two variables called x in our last example session
* The module variable x comes into existence before the temporary variable x and survives the call of function fun1() * During the call of fun1() , storage exists for both variables, so their values remain distinct 
### Default (Keyword) Arguments
* Missing values can be taken from the the function definition
* for example def fun1(x, y=10), when we call fun1() x can't be skipped but y can be.
* Create code for to perform the following task define a function which takes args as name, emailid, subscribe. the scbscribe parameter should be initialized with 'y'. Check the function execution by passing 'n' to default argument and do not pass it. 
## Higher-Order Functions
* a higher-order function expects a function and a set of data values as arguments.
* A higher order function separates the task of transforming each data value from the logic of accumulating the 
results.
### Functions as First-Class Data Objects
* can be assigned to variables
* passed as arguments to other functions
* returned as the values of other functions
```python
>>> abs
<built-in function abs>
>>> sqrt
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'sqrt' is not defined
>>> f1 =  abs
>>> f1(-5)
5
>>> import math
>>> math.sqrt
<built-in function sqrt>
>>> math.sqrt(5)
2.23606797749979
>>> math.sqrt(abs(-5))
2.23606797749979
```
* stored in data structures such as lists and dictionaries.
```python
>>> myfun = [abs, math.sqrt]
>>> myfun
[<built-in function abs>, <built-in function sqrt>]
>>> myfun[1] (5)
2.23606797749979
>>> myfun[0] (-5)
5
>>> myfun[2] (-5)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```
* Passing a function as an argument AND return function 
```python
>>> def fun1(farg, darg):
...     return farg(darg)
... 
>>> fun1(abs,-5)
5
>>> fun1(math.sqrt,5)
2.23606797749979
```
### Mapping
* applies a function to each value in a sequence and returns a new sequence of the results
* example :- list, a tuple, or a string
```python
>>> tup1 = (1,2,3,4)
>>> tup1
(1, 2, 3, 4)
>>> l1 = list(tup1)
>>> l1
[1, 2, 3, 4]

>>> str1 = ["123", "456", "789"]
>>> str1
['123', '456', '789']
>>> map(int str1)
>>> map(int, str1)
<map object at 0x7f8c5b4b7ba8>
>>> str2 = list(map(int, str1))
>>> str2
[123, 456, 789]
```
### Filtering
* a function called a predicate is applied to each value in a list. 
* If the predicate returns True , the value passes the test and is added to a filter object  
* Otherwise, the value is dropped from consideration.

```python
>>> list(range(10))
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> list(range(1, 10))
[1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> def even(n): return n % 2 == 0
... 
>>> list(filter(even, range(10)))
[0, 2, 4, 6, 8]
```
### Reducing
* list of values and repeatedly apply a function to accumulate a single data value.
```python
>>> l1 = list(range(1,11))
>>> l1
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>>> def add(x, y): return x + y
... 
>>> reduce
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'reduce' is not defined
>>> from functools import reduce
>>> reduce(add,l1)
55
```
### Anonymous Functions - Using lambda
* A lambda is an anonymous function. 
* It has no name of its own, but contains the names of its arguments as well as a single expression. 
* When the lambda is applied to its arguments, its expression is evaluated, and its value is returned.
* Syntax
```pyhton
lambda <argname-1,...,argname-n>:<expression>
```
* example 1 - add 2 numbers 
```python
>>> s = lambda a: a + 5
>>> print(s(2))
7
```
* example 2 - add 2 numbers 
```python
>>> s = lambda a, b: a + b
>>> print(s(2,3))
5
```
* example 3 - return lambda function
```python
>>> def doubleX(a):
...     return lambda x: x * a
... 
>>> double = doubleX(5)
>>> print(double(2))
10
```
* example 4 - use reduce using lambda
```python
>>> from functools import reduce
>>> l1 = [1,2,3,4,5]
[1, 2, 3, 4, 5]
>>> reduce(lambda x, y: x + y, l1)
15
```

Ref : Kenneth A. Lambert, Martin Osborne, “Fundamentals of Python: First Programs, Cengage Learning”, second edition, 2018, ISBN 13:978-1337560092