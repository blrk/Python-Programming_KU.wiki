### Object Oriented Programming
* Object-based programming involves the use of objects, classes, and methods to solve problems
* ** techniques**
* **Data encapsulation :** Restricting the manipulation of an object’s state by external users to a set of method calls.
* **Inheritance :** Allowing a class to automatically reuse and extend the code of similar but more general classes.
* **Polymorphism :** Allowing several different classes to use the same general method names.
* Syntax for creating inherited classes 
```python
class < new class name > ( < existing class name > ):
```
### Python - public, private and protected Access Modifiers
### public modifier
* Public members are accessible from outside the class. 
* The object of the same class is required to invoke a public method.
```python
class Person:       
    def __init__(self, id, name):
        self.id = id     #public member
        self.name = name #public member
        
p = Person(101,"blrk") # called init method
print(p.id)    # accessible outside the class
print(p.name)  # accessible outside the class
```
* output
<pre>
runfile('/home/blrk/python/derived/visibility-mod.py', wdir='/home/blrk/python/derived')
101
blrk
</pre>
### Protected modifier
* Protected members of a class are accessible from within the class and are also available to its sub-classes. 
* No other environment is permitted access to it. 
* This enables specific resources of the parent class to be inherited by the child class.
```python
class Person:         
    def __init__(self, id, name):
        self._id = id     #protected member
        self._name = name #protected member
        
p = Person(101,"blrk")
print(p.id)    # not accessible outside the class
print(p.name)  # not accessible outside the class
```
* Output
<pre>
  File "/home/blrk/python/derived/visibility-mod.py", line 7, in <module>
    print(p.id)    # not accessible outside the class
AttributeError: 'Person' object has no attribute 'id'
</pre>
* Access Scope for protected (inside the class)
```python
class Person:         
    def __init__(self, id, name):
        self._id = id     #protected member
        self._name = name #protected member
    
    def printPerson(self):
        print("Id:",self._id) #accessible inside the class
        print("Name:",self._name)
        
p = Person(101,"blrk")
p.printPerson()
```
<pre>
runfile('/home/blrk/python/derived/visibility-mod.py', wdir='/home/blrk/python/derived')
Id: 101
Name: blrk
</pre>
* Access Scope for protected (derived class)
```python
class First:
    def __init__(self, x):
        self._x = x # protected member
        
class Second (First):
    def __init__(self, x):
        First.__init__(self, x) #calling base class init
        
    def display(self):
        print("X:", self._x) # x accessible in derived class
        
obj1 = Second(10)
obj1.display()
```
* Output
<pre>
runfile('/home/blrk/python/derived/protected.py', wdir='/home/blrk/python/derived')
X: 10
</pre>
### private 
* variable/method with double underscore to emulate the behavior of protected and private access specifiers.
* not accessible from the derived class
```python
class Person:         
    def __init__(self, id, name):
        self.__id = id     #private member
        self.__name = name #private member
    
    def printPerson(self):
        print("Id:",self.__id) #accessible inside the class
        print("Name:",self.__name)
        
p = Person(101,"blrk")
p.printPerson() # through public method of class access is possible
print("ID:",p.__id) # not accessible outside the class
```
<pre>
Id: 101
Name: blrk
Traceback (most recent call last):

  File "<ipython-input-29-ea6c3c49c54a>", line 13, in <module>
    print("ID:",p.__id) # not accessible outside the class

AttributeError: 'Person' object has no attribute '__id'
</pre>
### Different forms of Inheritance
* **Single :** When a child class inherits from only one parent class, it is called as single inheritance. 
* **Multiple :** When a child class inherits from multiple parent classes, it is called as multiple inheritance.
* **Multi Level:** When a child class becomes a parent class for another child class.
* **Hierarchical :** More than one derived classes are created from a single base.
* **Hybrid:** This form combines more than one form of inheritance. Basically, it is a blend of more than one type of inheritance.
* The following figure shows the different ways to inherit
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/img/Types-of-Inheritance-1.jpg" width="700" height="200">

### Example 1 - Single Inheritance 
```python
class Person:     # base class  
    def __init__(self, id, name): # init base class 
        self.__id = id #private member
        self.__name = name  
  
    def printPerson(self):
        print("ID:",self.__id)
        print("Name:",self.__name)        

class Account (Person): # derived class
    def __init__(self, id, name, accno): # init derived class or constructor
        Person.__init__(self, id, name) # calling init of base class
        self.__accno = accno
        
    def printAccount(self):
        print("Acc No:", self.__accno)
            
obj1 = Account(101,"blrk",1001)
obj1.printPerson()
obj1.printAccount()
```
* output
<pre>
runfile('/home/blrk/python/derived/simple.py', wdir='/home/blrk/python/derived')
ID: 101
Name: blrk
Acc No: 1001
</pre>
### Example 2 - Hierarchical inheritance 
```python
class Person:     # base class  
    def __init__(self, id, name): # init base class 
        self.__id = id #private member
        self.__name = name  
  
    def printPerson(self):
        print("ID:",self.__id)
        print("Name:",self.__name)        

class Account (Person): # derived class
    def __init__(self, id, name, accno): # init derived class or constructor
        Person.__init__(self, id, name) # calling init of base class
        self.__accno = accno
        
    def printAccount(self):
        print("Acc No:", self.__accno)
        
class LoanAccount (Person): # derived class
    def __init__(self, id, name, accno): # init derived class or constructor
        Person.__init__(self, id, name) # calling init of base class
        self.__laccno = accno # private member of the Loan class
        
    def printLoanAccount(self):
        print("Loan Acc No:", self.__laccno)
            
obj1 = Account(101,"blrk",1001)
obj1.printPerson()
obj1.printAccount()
print("-------------------")
obj2 = LoanAccount(102,"Kevin",2001)
obj2.printPerson()
obj2.printLoanAccount()
```
* output
<pre>
runfile('/home/blrk/python/derived/hierar.py', wdir='/home/blrk/python/derived')
ID: 101
Name: blrk
Acc No: 1001
-------------------
ID: 102
Name: Kevin
Loan Acc No: 2001
</pre>