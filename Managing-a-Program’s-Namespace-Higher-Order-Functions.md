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


***

Ref : Kenneth A. Lambert, Martin Osborne, “Fundamentals of Python: First Programs, Cengage Learning”, second edition, 2018, ISBN 13:978-1337560092