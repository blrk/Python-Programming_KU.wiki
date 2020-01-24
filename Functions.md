### Defining Simple Functions
* functions allows us to organize our code in existing scripts more effectively
### The Syntax of Simple Function Definitions
<pre>
def my_function():
  print("Hello from a function")
</pre>

### Calling a Function
<pre>
my_function()
</pre>

### Parameters and Arguments
* parameter is the name used in the function definition for an argument that is passed to the function when it is called.
<pre>
def greetings(fname):
  print("welcome" + fname)

greetings("rk")
greetings("Kevin")
</pre>

### The return Statement
* return statement at each exit point of a function when that function should explicitly return a value
<pre>
return <expression>
</pre>

### Defining a main Function
* scripts that include the definitions of several cooperating functions
* often useful to define a special function named main that serves as the entry point for the script
* This function usually expects no arguments and returns no value
<pre>
def main():
    #statements
def other_functions():
    #statements

# entry point
main()
</pre>

