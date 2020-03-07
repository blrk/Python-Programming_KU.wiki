### try and except in Python
* used to handle error and exception
* Error : syntax error (parser unable to understand the code)
* Look at the following example
```python
prrint("hello")
Traceback (most recent call last):

  File "<ipython-input-28-35d1deb6c5da>", line 1, in <module>
    prrint("hello")

NameError: name 'prrint' is not defined
```
* Exception : Errors that are detected during execution of code. 
* Look at the following example - division by zero
```python
10/0
Traceback (most recent call last):

  File "<ipython-input-29-e574edb36883>", line 1, in <module>
    10/0

ZeroDivisionError: division by zero
```
### Types of Exception 
* IOError : if file can’t be opened
* KeyboardInterrupt : when an unrequired key is pressed by the user
* ValueError : when built-in function receives a wrong argument
* EOFError : if End-Of-File is hit without reading any data
* ImportError : if it is unable to find the module
### try except - syntax
```python
try:
    # python statements 
except:
    # python statements 
```
### Example - division by zero (single exception)
```python
def div(x, y):
    try:
        res = x / y
        print("Result :",res)
    except ZeroDivisionError:
        print("Error!! you are trying to divide a number by zero!")
  
div(10,2)          
div(7,0)
```
<pre>
runfile('/home/blrk/python/try-catch/try1.py', wdir='/home/blrk/python/try-catch')
Result : 5.0
Error!! you are trying to divide a number by zero!
</pre>
### Multi Exceptions
```python
def myFunction(x, y):
    try:
        print(x/y)
        print("this will not run")
        print("10" / 2)
    except TypeError:
        print("incompactible types")
    except ZeroDivisionError:
        print("yeah! you are trying to divide a number by zero")
        
myFunction(8,0)
print("----------------")
myFunction(8,2)            
```
<pre>
runfile('/home/blrk/python/try-catch/multi-try.py', wdir='/home/blrk/python/try-catch')
yeah! you are trying to divide a number by zero
----------------
4.0
this will not run
incompactible types
</pre>
### Else in try except 
* else keyword to define a block of code to be executed if no errors were raised
```python
def myFunction(x, y):
    try:
        print(x/y)           
    except ZeroDivisionError:
        print("yeah! you are trying to divide a number by zero")
    else:
        print("code is fine")
        
myFunction(8,0)
print("----------------")
myFunction(8,2)
```
<pre>
runfile('/home/blrk/python/try-catch/else-try.py', wdir='/home/blrk/python/try-catch')
yeah! you are trying to divide a number by zero
----------------
4.0
code is fine
</pre>            
### Finally 
* executed regardless if the try block raises an error or not.
```python
def myFunction(x, y):
    try:
        print(x/y)           
    except ZeroDivisionError:
        print("yeah! you are trying to divide a number by zero")
    finally:
        print("code is fine")
        
myFunction(8,0)
print("----------------")
myFunction(8,2)
```
<pre>
runfile('/home/blrk/python/try-catch/finally-try.py', wdir='/home/blrk/python/try-catch')
yeah! you are trying to divide a number by zero
code is fine
----------------
4.0
code is fine
</pre>            