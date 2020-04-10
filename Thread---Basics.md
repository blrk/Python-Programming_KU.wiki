### Threads
* Thread is a piece of code in execution :arrow_right: (belong to a process or created by a process) 
* For example a web browser may use different processes to handle different operations such as load an image and load format and print the text
* Thread is an object in python. 
* It can keep data, run like methods, store the data.
* A run method has to run before beginning the execution of any thread
* During the lifetime of a thread it crosses various status.
* Example - My first thread
``` python
from threading import Thread

class MyFirstThread(Thread):
    def __init__(self):
        Thread.__init__(slef, name="MyFirstThread)
        
    def run(self): #put logic here 
        print("Hey my name is :",self.getName())
        
p1 = MyFirstThread()
p1.start()
```
* Output 

``
runfile('/home/blrk/python-class/thread-demo/first-thread.py', wdir='/home/blrk/python-class/thread-demo')
Hey my name is: MyFirstThread
``