### join() and isAlive() methods

***
### join()
* Wait until the thread terminates. 
* blocks the calling thread until the thread whose join() method is called terminates
* termination: normal | unhandled exception | timeout occurs
### is_alive()
* Return whether the thread is alive or not.
* This method returns True if the thread is running otherwise return false.
* exxample 
```python
from threading import Thread
import time 

class Table(Thread):    
    def __init__(self, n):
        Thread.__init__(self, name="Table")
        self.__number = n
        
    def run(self):
        for i in range(1, 11):
            print(i, "x", self.__number, "=", i * self.__number)           

if __name__ == "__main__":    
    print("**main thread starts")
    t1 = Table(5)  
    t2 = Table(3)
    t1.start()
    t1.join()
    print("status of t2 before start", t2.isAlive())
    t2.start()
    t2.join()
    print("status of t2", t2.isAlive())
    print("**end of Main**")         
```
* output
<pre>
runfile('/home/blrk/python/thread/multi-thread.py', wdir='/home/blrk/python/thread')
**main thread starts
1 x 5 = 5
2 x 5 = 10
3 x 5 = 15
4 x 5 = 20
5 x 5 = 25
6 x 5 = 30
7 x 5 = 35
8 x 5 = 40
9 x 5 = 45
10 x 5 = 50
status of t2 before start False
1 x 3 = 3
2 x 3 = 6
3 x 3 = 9
4 x 3 = 12
5 x 3 = 15
6 x 3 = 18
7 x 3 = 21
8 x 3 = 24
9 x 3 = 27
10 x 3 = 30
status of t2 False
**end of Main**
</pre>

