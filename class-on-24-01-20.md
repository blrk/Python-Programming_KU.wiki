### Defining Simple Functions
<pre>
def greetings():
    print("welcome")

#fun call
greetings()

(base) blrk@rk-lpc:~/python-class> python3.7 fun1.py 
welcome
</pre>
### function with one argument 
<pre>
def greetings(name):
    print("welcome " + name)

#fun call
fname = input("Give your first name:")
greetings(fname)

(base) blrk@rk-lpc:~/python-class> python3.7 fun2.py 
Give your first name:John
welcome John
</pre>
<pre>
>>> def sum(a, b):
...     return a + b
... 
>>> sum(1,2)
3
</pre>

### main function
<pre>
def main():
    print("Main execution started")
    print("sum is:",add(10,2))
    print("Adult:",isAdult(16))
    print("Adult:",isAdult(20))

def add(a, b):
    return(a + b)

def isAdult(age):
    if age > 17:
        return True
    else:
        return False
# program entry point
main()

(base) blrk@rk-lpc:~/python> python3.7 fun.py 
Main execution started
sum is: 12
Adult: False
Adult: True
</pre>
