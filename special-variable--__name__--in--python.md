### __name__ | A Special variable
* no main() method in Python
* when we run a python a code, the python interpreter execute the code at level 0 indentation 
* Before starting the execution any python program, the interpreter will define set of variables
* __name__ is one of that variable 
* If the source file is executed then "__name__" will be set as "__main__"
* suppose, the source file is imported then the "__name__" will be set as program name. 
* example - demo1.py
```python
print("Demo1 first line") # this line executes first

print("Demo1:", __name__)

if __name__ == "__main__":
    print("demo1 main is running")    
else:
    print("demo1 is imported") # executes when imported 
```
* output 
<pre>
runfile('/home/blrk/python/thread/demo1.py', wdir='/home/blrk/python/thread')
Demo1 first line
Demo1: __main__
demo1 main is running
</pre>

* Example - demo2.py
```python
import demo1

print("Demo2:", __name__)

if __name__ == "__main__":
    print("demo2 main is running")   
```
* output
<pre>
runfile('/home/blrk/python/thread/demo2.py', wdir='/home/blrk/python/thread')
Demo1 first line
Demo1: demo1
demo1 is imported
Demo2: __main__
demo2 main is running
</pre>

### How to create a main() method for python?

```python
def main():
    print("Hello World!")

if __name__ == "__main__":
    main()
```
* In this code, there is a function called main() that prints the phrase Hello World! when the Python interpreter executes it. 
* There is also a conditional (or if) statement that checks the value of __name__ and compares it to the string "__main__". 
* When the if statement evaluates to True, the Python interpreter executes main().
* This code pattern is quite common in Python files that you want to be executed as a script and imported in another module.

### Best Practices for Python Main Functions
* You will learn about four best practices to make sure that your code can serve a dual purpose:
  * Put most code into a function or class.
  * Use __name__ to control execution of your code.
  * Create a function called main() to contain the code you want to run.
  * Call other functions from main().

### Write a program to find the sum of the series 
* $$
1^2 + 2^2 + .... + N^2
$$

```python
# 1^2 + 2^2 + ... N^2
def sumOfSeries(n):
    s = 0
    for i in range(1, n+1):
        s += (i * i)
    return s    
    
    
def main():
   res = sumOfSeries(5)
   print("Sum of the series is: ", res)
   
if __name__ == "__main__":
    main()
```



