### Python sleep
* Python has a module named **time** which provides several useful functions to handle time-related tasks. 
* One of the popular functions among them is sleep()
* It suspends execution of the thread for the given number of seconds
* seconds can be given as floating point number to indicate a more precise sleep time
```python
from time import sleep

print("My first line printed")
sleep(5)
print("My second line printed after 5 seconds delay")
```
* output
<pre>
runfile('/home/blrk/sleep1.py', wdir='/home/blrk')
My first line printed
My second line printed after 5 seconds delay
</pre>

### sleep() in multi thread scenario
```python
from threading import Thread
import threading
import time

class Class1(Thread):
    def __init__(self):
        Thread.__init__(self)
        
    def run(self):
        for i in range(1,5):
            print(threading.current_thread().getName()+str(" i=")+str(i)+str("\n"))
 
t1 = Class1() 
t1.setName("T1")
t2 = Class1()
t2.setName("T2")
t1.start()

t2.start()
```
* output
<pre>
runfile('/home/blrk/python/thread/multi-thread2.py', wdir='/home/blrk/python/thread')
T1 i=1
T2 i=1

T2 i=2

T2 i=3

T2 i=4


T1 i=2

T1 i=3

T1 i=4
</pre>
### Good Practice 
```python
from threading import Thread
import threading
import time

class Class1(Thread):
    def __init__(self):
        Thread.__init__(self)
        
    def run(self):
        for i in range(1,5):
            print(threading.current_thread().getName()+str(" i=")+str(i)+str("\n"))
 
if __name__ == '__main__':
    print("starting of main thread")
    t1 = Class1() 
    t1.setName("T1")
    t2 = Class1()
    t2.setName("T2")
    t1.start()
    t2.start()
```
* Output
<pre>
runfile('/home/blrk/python/thread/multi-thread2.py', wdir='/home/blrk/python/thread')
starting of main thread
T1 i=1
T2 i=1

T2 i=2


T2 i=3

T2 i=4

T1 i=2

T1 i=3

T1 i=4
</pre>