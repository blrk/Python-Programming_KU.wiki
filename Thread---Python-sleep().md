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
