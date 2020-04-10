### Threads
* Thread is a piece of code in execution :arrow_right: (belong to a process or created by a process) 
* For example a web browser may use different processes to handle different operations such as load an image and load format and print the text
* Thread is an object in python. 
* It can keep data, run like methods, store the data.
* A run method has to run before beginning the execution of any thread
* During the lifetime of a thread it crosses various status.
### Life  cycle of a thread
* The following figure illustrates the life time of a thread

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/Thread-life-cyc.png" width="500" height="300">

* CPU execute the process based on time slice manner. 
* the ready to run threads are available in the **ready queue**
* After the thread is created, a thread remains inactive until someone runs its start method. 
* Running this method also makes the thread “ready” and places a reference to it in the ready queue. 
* A queue is a data structure that enforces firstcome, first-served access to a single resource. 
* The resource in this case is the CPU, which can execute the instructions of just one thread at a time. 
* A newly started thread’s run method is also activated. 
* However, before its first instruction can be executed, the thread must wait its turn in the ready queue for access to the CPU. 
* After the thread gets access to the CPU and executes some instructions in its run method, the thread can lose access to the CPU in several ways: 
* **Time-out** 
  * Python programs automatically time-out a running thread every few milliseconds.   
  * The process of automatically timing-out, also known as time slicing, has the effect of pausing the running thread’s execution and sending it to the rear of the ready queue. 
  * The thread at the front of the ready queue is then given access to the CPU.
* **Sleep** 
  * A thread can be put to sleep for a given number of milliseconds.
  * When the thread wakes up, it goes to the rear of the ready queue.
* **Block** 
  * A thread can wait for some event, such as user input, to occur.
  * When a blocked thread is notified that an event has occurred, it goes to the rear of the ready queue.
* **Wait** 
  * A thread can voluntarily relinquish the CPU to wait for some condition to become true. 
  * A waiting thread can be notified when the condition becomes true and move again to the rear of the ready queue.
* **Stop**
  * When a thread’s run method has executed its last instruction, the thread dies
* **context switch**
  * When a thread gives up the CPU, the computer saves its state, so that when the thread returns to the CPU, its run method can pick up where it left off.
### Implement thread in a python program
* Common way to create a thread is to define a class that extends the class threading.Thread 
* new class should include a run method that executes the algorithm in the new thread. 
* The start method places a thread at the rear of the ready queue.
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