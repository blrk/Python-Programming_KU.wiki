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



 