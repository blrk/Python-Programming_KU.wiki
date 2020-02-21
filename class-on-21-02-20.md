<pre>
>>> import math
>>> sqrt
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'sqrt' is not defined
>>> math.srt
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: module 'math' has no attribute 'srt'
>>> 
>>> 
>>> 
>>> 
>>> 
>>> 
KeyboardInterrupt
>>> 
[1]+  Stopped                 python3.7
(base) blrk@rk-lpc:~/python-class> 
(base) blrk@rk-lpc:~/python-class> 
(base) blrk@rk-lpc:~/python-class> 
(base) blrk@rk-lpc:~/python-class> 
(base) blrk@rk-lpc:~/python-class> clear

(base) blrk@rk-lpc:~/python-class> python3.7
Python 3.7.3 (default, Mar 27 2019, 22:11:17) 
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import math
>>> math.sqrt
<built-in function sqrt>
>>> abs
<built-in function abs>
>>> abs(-5)
5
>>> f1 = abs
>>> f1(-5)
5
>>> math.sqrt(5)
2.23606797749979
>>> f2 = math.sqrt
>>> f2(5)
2.23606797749979
>>> myfun = [abs, math.sqrt]
>>> myfun
[<built-in function abs>, <built-in function sqrt>]
>>> l1 = [1,2,3,4,5]
>>> l1
[1, 2, 3, 4, 5]
>>> l1[0]
1
>>> l1[1]
2
>>> l1[10]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
>>> myfun
[<built-in function abs>, <built-in function sqrt>]
>>> myfun[0](-5)
5
>>> myfun[1](5)
2.23606797749979
>>> myfun[2](5)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
>>> def fun1(arg1, arg2):
...     return arg1(arg2)
... 
>>> fun1(abs,-5)
5
>>> fun1(math.sqrt,5)
2.23606797749979
>>> tup1 = (1,2,3,4,5)
>>> tup1
(1, 2, 3, 4, 5)
>>> l2 = list(tup1)
>>> l2
[1, 2, 3, 4, 5]
>>> str1 = ["50", "100", "150", "200"]
>>> str1
['50', '100', '150', '200']
>>> map(int, str1)
<map object at 0x7fe12d9495f8>
>>> str2 = list(map(int, str1))
>>> str2
[50, 100, 150, 200]
>>> l3 = list(map(int, str1))
>>> l3
[50, 100, 150, 200]
>>> list(range(10))
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> list(range(1,11))
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>>> l4 = list(range(1,11))
>>> l4
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>>> def even(x): return x % 2 == 0
... 
>>> filter
<class 'filter'>
>>> filter(even, range(10))
<filter object at 0x7fe12d949630>
>>> l5 = filter(even, range(10))
>>> l5
<filter object at 0x7fe12d9496d8>
>>> l5 = list(filter(even, range(10)))
>>> l5
[0, 2, 4, 6, 8]
>>> l5 = list(filter(even, range(1,11)))
>>> l5
[2, 4, 6, 8, 10]
>>> l1 = list(range(1,11))
>>> l1
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>>> def add(x, y): return x + y
... 
>>> from functools import reduce
>>> reduce(add,l1)
55
>>> z = lamda a: a + 5
  File "<stdin>", line 1
    z = lamda a: a + 5
              ^
SyntaxError: invalid syntax
>>> z = lambda a: a + 5
>>> print(z(2))
7
>>> 
>>> z
<function <lambda> at 0x7fe12d93a378>
>>> y = lambda a, b: a + b
>>> print(y(10,20))
30
>>> def doubleN(a):
...     return lambda x: x * a
... 
>>> print(doubleN(2))
<function doubleN.<locals>.<lambda> at 0x7fe12d93a510>
>>> t = doubleN(2)
>>> t
<function doubleN.<locals>.<lambda> at 0x7fe12d93a510>
>>> t = doubleN(2)
>>> print(t(2))
4

</pre>