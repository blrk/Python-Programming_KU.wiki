### _ _name_ _ Special variable 
* no main() method in python such as in C++ or Java
* python code is executed by the interpreter 
* As soon as we run a python code the interpreter starts the execution of 0 level indent code 
* Before the execution of any code Python define set of builtin variables 
* _ _ name_ _ is one of that variable 
* If the source file is executed the interpreter sets "_ _main_ _" to the _ _name_ _ variable
* Suppose, the source is imported to another file _ _name_ _ is set with the program name(module name)
* example - demo1
```python
print("Demo1 first line") # this line executes first

print("Demo1:", __name__)

if __name__ == "__main__":
    print("demo1 main is running")    
else:
    print("demo1 is imported") # executes when imported 
```
* example - demo2
```python
import demo1

print("Demo2:", __name__)

if __name__ == "__main__":
    print("demo2 main is running")   
```
* output - running demo1
<pre>
runfile('/home/blrk/python/thread/demo1.py', wdir='/home/blrk/python/thread')
Demo1 first line
Demo1: __main__
demo1 main is running
</pre>

* output - running demo2 
<pre>
runfile('/home/blrk/python/thread/demo2.py', wdir='/home/blrk/python/thread')
Demo1 first line
Demo1: demo1
demo1 is imported
Demo2: __main__
demo2 main is running
Show from Demo1
</pre>
 