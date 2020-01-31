### Defining Simple Functions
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
