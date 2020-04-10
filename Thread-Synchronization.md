### What is Producer, Consumer problem? 
* Assume a assembly line in a factory
* Person 1 produce an item 
* Person 2 inspect the item and pass it for packing 
* Here, in this example **Person1 (p1)** :arrow_right: **Producer** and **Person2 (p2)** :arrow_right: **Consumer**  
### Requirements 
* A producer must produce each item before a consumer consumes it.
* Each item must be consumed before the producer produces the next item.
* A consumer must consume each item just once.
### Example 
```python
from threading import Thread

chocolates = ['white', 'milk', 'dark'] 
tray = []

class Producer(Thread):    
    def __init__(self):
        Thread.__init__(self, name="Producer")              
        
    def run(self):  # producer produce 
        global chocolates, tray           
        for i in range(0,3):
            tray.append(chocolates[i])
            
class Consumer(Thread):
    def __init__(self):
        Thread.__init__(self)

    def run(self): # consumer consumes 
        global chocolates, tray
        for j in range(0,3):
            print(tray[0])
            tray.clear()
          
if __name__ == "__main__":  
    print("** main starts**")
    p = Producer()
    c = Consumer()  
    p.start()
    c.start()
    print("** main ends**")
```
* Output 
<pre>
runfile('/home/blrk/python/thread/multi-thread.py', wdir='/home/blrk/python/thread')
** main starts**
white
** main ends**
Exception in thread Thread-210:
Traceback (most recent call last):
  File "/home/blrk/anaconda3/lib/python3.7/threading.py", line 917, in _bootstrap_inner
    self.run()
  File "/home/blrk/python/thread/multi-thread.py", line 23, in run
    print(tray[0])
IndexError: list index out of range
</pre>

### Condition Object - Thread Synchronization 
* 
### Condition class methods
* **acquire(args)** :arrow_right: used to acquire the lock. 
* **release()** :arrow_right: used to release the lock 
* **wait([timeout])** :arrow_right: used to block the thread and make it wait until some other thread notifies it. called when the calling thread has acquired the lock
* **notify()** :arrow_right: wakes up any thread waiting on the corresponding condition. only be called when the calling thread has acquired the lock. 
### synchronized program - Producer Consumer
```python
from threading import Thread, Condition


chocolates = ['white', 'milk', 'dark']
tray = []

#condition object
con = Condition()

class Producer(Thread):
    def __init__(self):
        Thread.__init__(self, name="Producer")

    def run(self):  # producer produce 
        global chocolates, tray
        for i in range(0,3):
            con.acquire() #acquire the lock
            tray.append(chocolates[i]) #placing an item 
            print(tray[0]+" chocolate produced") #print it 
            con.notify()  #notify
            con.wait()  # wait for the consumer to consume
            con.release() # release the lock

class Consumer(Thread):
    def __init__(self):
        Thread.__init__(self)

    def run(self): # consumer consumes 
        global chocolates, tray
        for j in range(0,3):
            con.acquire() # get the lock
            if len(tray) == 0: #check items exists in the tray
                print("waitting for the producer")
                con.wait()
            print(tray[0] + " chocolate consumed") # consume an item 
            tray.clear()   # clear the tray            
            con.notify() #notify 
            if j < 2:
                con.wait()  #wait for the producer to produce
            con.release()  # release the lock   

if __name__ == "__main__":
    p = Producer()
    c = Consumer()
    c.start()
    p.start()
```
* output
<pre>
(base) blrk@rk-lpc:~/python/thread> python multi-thread.py 
waitting for the producer
white chocolate produced
white chocolate consumed
milk chocolate produced
milk chocolate consumed
dark chocolate produced
dark chocolate consumed
</pre>



 