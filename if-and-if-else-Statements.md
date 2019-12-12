# if statement
* if statement is the most simple decision making statement. It is used to decide whether a certain statement or block of statements will be executed or not 
Syntax:
***

<pre>
if condition:           
   # Statements to execute if
   # condition is true

if condition:
   statement1
statement2

# Here if the condition is true, if block 
# will consider only statement1 to be inside 
# its block.
</pre>

Example:
***
<pre>
x = 8
if (x > 5): 
   print ("If block executed") 
print ("If block Not executed") 
</pre>
* Note: change the value of x to 2 and run 

# if- else
* The if statement alone tells us that if a condition is true it will execute a block of statements and if the condition is false it won’t. But what if we want to do something else if the condition is false. 
* Here comes the else statement. We can use the else statement with if statement to execute a block of code when the condition is false.

Syntax:
***
<pre>
if (condition):
    # Executes this block if
    # condition is true
else:
    # Executes this block if
    # condition is false
</pre>