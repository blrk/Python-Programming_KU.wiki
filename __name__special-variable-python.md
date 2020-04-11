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
