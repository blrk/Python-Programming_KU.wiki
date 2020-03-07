### Defining Simple Functions
```python
def greetings():
    print("welcome")

#fun call
greetings()
```
* output
<pre>
(base) blrk@rk-lpc:~/python-class> python3.7 fun1.py 
welcome
</pre>
### function with one argument 
```python
def greetings(name):
    print("welcome " + name)

#fun call
fname = input("Give your first name:")
greetings(fname)
```
* output
<pre>
(base) blrk@rk-lpc:~/python-class> python3.7 fun2.py 
Give your first name:John
welcome John
</pre>
### add two numbers using function
```python
def add(a, b):
    return(a + b)

print("sum is :", add(10,20))
```
* output
<pre>
(base) blrk@rk-lpc:~/python-class> python3.7 fun3.py 
sum is : 30
</pre>
### function do it in command line
```python
>>> def sum(a, b):
...     return a + b
... 
>>> sum(1,2)
3
```
### demo of main function - simple
```python
def main():
    print("main is called")

# entry point 
main()
```
* output
<pre>
(base) blrk@rk-lpc:~/python-class> python3.7 fun4.py 
main is called
</pre>

### more functions and main function 
```python
def main():
    print("Main execution started")
    print("sum is:",add(10,2))
    print("Adult:",isAdult(16))
    print("Adult:",isAdult(20))

def add(a, b):
    return(a + b)

def isAdult(age):
    if age > 17:
        return True
    else:
        return False
# program entry point
main()
```
*output
<pre>
(base) blrk@rk-lpc:~/python> python3.7 fun.py 
Main execution started
sum is: 12
Adult: False
Adult: True
</pre>
