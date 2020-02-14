### Managing a Program’s Namespace
* how a program’s namespace—that is, the set of its variables and their values—is structured and how you can control it via good design principles.
### Module Variables, Parameters, and Temporary Variables
* refer the following code, run it and see the output, comment the last line of code and run again and see the output. what is your understating?

<pre>
city = {1: 'Chennai', 2: 'Coimbatore', 3: ' Bangalore'}
  
def fun1(x):
    print("x:",x)
    print("Dict val from fun1:", city.get(2))
    y = 20

fun1(10)
print(y)
</pre>
### Module Variables, Parameters, and Temporary Variables
* Module variables : city, fun1
* Parameter : x
* Temporary Variable : y
* Method Name : get
### Scope
* Python, a name’s scope is the area of program where the variable is accessible
* Loo at the following example
<pre>
city = {1: 'Chennai', 2: 'Coimbatore', 3: ' Bangalore'}

def fun1(x):
    print("x:",x)
    print("Dict val from fun1:", city.get(2))
    y = 20

fun1(10)
print(y)

Output:
(base) blrk@rk-lpc:~/python/fun> python name-var-fun.py 
x: 10
Dict val from fun1: Coimbatore
Traceback (most recent call last):
  File "name-var-fun.py", line 9, in <module>
    print(y)
NameError: name 'y' is not defined

</pre>
* y is not accessible because it is not in the scope
* Let us see one more example 
<pre>
x = 11

def fun1():
    x = 21
    print("x:",x)

fun1()

Output:
(base) blrk@rk-lpc:~/python/fun> python scope.py 
x: 21
</pre>
### Lifetime
* The concept of lifetime explains the existence of two variables called x in our last example session
* The module variable x comes into existence before the temporary variable x and survives the call of function fun1() * During the call of fun1() , storage exists for both variables, so their values remain distinct 
### Default (Keyword) Arguments
* Missing values can be taken from the the function definition
* for example def fun1(x, y=10), when we call fun1() x can't be skipped but y can be.
* Create code for to perform the following task define a function which takes args as name, emailid, subscribe. the scbscribe parameter should be initialized with 'y'. Check the function execution by passing 'n' to default argument and do not pass it. 

***

Ref : Kenneth A. Lambert, Martin Osborne, “Fundamentals of Python: First Programs, Cengage Learning”, second edition, 2018, ISBN 13:978-1337560092