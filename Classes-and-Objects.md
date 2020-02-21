### Some facts about Python
* Python is an object oriented programming language.
* Almost everything in Python is an object, with its properties and methods.
### class
* A class is a user-defined blueprint or prototype from which objects are created. 
* Classes provide a means of bundling data and functionality together. 
* Creating a new class creates a new type of object, allowing new instances of that type to be made. 
* Each class instance can have attributes attached to it for maintaining its state. 
* Class instances can also have methods (defined by its class) for modifying its state.
* example 1
<pre>
class Number:
    x = 10

obj1 = Number()
print("value of x:", obj1.x)

(base) blrk@rk-lpc:~/python> python class1.py 
value of x: 10
</pre>
* example 2 - using methods
<pre>
class Number:
    x = 10

    def printNumber():
        print("value of x:", obj1.x)

obj1 = Number()
obj1.printNumber()

(base) blrk@rk-lpc:~/python> python class2.py 
Traceback (most recent call last):
  File "class2.py", line 8, in <module>
    obj1.printNumber()
TypeError: printNumber() takes 0 positional arguments but 1 was given
</pre>
* What change needed?
<pre>
class Number:
    x = 10

    def printNumber(self):
        print("value of x:", obj1.x)

obj1 = Number()
obj1.printNumber()

(base) blrk@rk-lpc:~/python> python class2.py 
value of x: 10
</pre>
* **Why Self**
* Class methods must have an extra first parameter in method definition. 
* We do not give a value for this parameter when we call the method, Python provides it.
* If we have a method which takes no arguments, then we still have to have one argument.
* It does not have to be named self , you can call it whatever you like
### __init__ method
* The _ _init_ _ method is similar to constructors in C++ and Java. 
* Constructors are used to initialize the object’s state. 
* work like methods, a constructor also contains collection of statements that are executed at time of Object creation. 
* It is run as soon as an object of a class is instantiated. 
* The method is useful to do any initialization you want to do with your object.
* example 3 - using init / constructors
<pre>
class Number:
    
    def __init__(self, a):
        self.x = a

    def printNumber(self):
        print("value of x:", self.x)

obj1 = Number(10)
obj1.printNumber()

(base) blrk@rk-lpc:~/python> python class3.py 
value of x: 10
</pre>



