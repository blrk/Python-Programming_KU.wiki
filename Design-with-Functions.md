### Design with Functions
* Design is important in constructing software systems
### Functions as Abstraction Mechanisms
* In any software development resulting code would be extremely complex, difficult to verify, and almost impossible to maintain
* People cope with complexity by developing a mechanism to simplify or hide it.
* that mechanism is called an abstraction
### Functions Eliminate Redundancy
* functions serve as abstraction mechanisms is by eliminating redundant, or repetitious, code.
### Functions Hide Complexity
* functions serve as abstraction mechanisms is by hiding complicated details
### Functions Support General Methods with Systematic Variations
* An algorithm is a general method for solving a class of problems. 
* The individual problems that make up a class of problems are known as problem instances.
* The problem instances for our summation algorithm are the pairs of numbers that specify the lower and upper bounds of the range of numbers to be summed
### Functions Support the Division of Labor
* In a computer program, functions can enforce a division of labor. 
* Ideally, each function performs a single coherent task, such as computing a summation or formatting a table of data for output. 
* Each function is responsible for using certain data, computing certain results, and returning these to the parts of the program that requested them.
### Problem Solving with Top-Down Design
* breaks the problem into smaller, more manageable sub problems
* it is known as a process known as problem decomposition
### Text-Analysis Program
* main function
  * countSentences: i/p: string o/p: int
  * countWords: i/p : string o/p : int
### Recursive Functions
* subproblems can all be solved by using the same function. 
* This design strategy is called recursive design, and the resulting functions are called recursive functions.
### Do it yourself
* Create a function named printRange. It takes 2 int values as parameter. The first parameter must be lesser than the second tetrameter. Inside the function write a code to increment first param and print it. Continue this operation until the first parameter <= the second parameter.  
* Perform the above task using a recursive function
* Create a recursive function to find the factorial of a number. 
* Print a fibonacci series of the given number using recursive function
### Infinite Recursion
* function can (theoretically) continue executing forever, a situation known as infinite recursion
* arises when the programmer fails to specify the base case or to reduce the size of the problem in a way that terminates the recursive process
* Python virtual machine eventually runs out of memory resources to manage the process, so it halts execution with
an error message
* copy and run the following code
```python
def runForever(x):
    if x > 0:
        runForever(x)
    else:
        runForever(x-1)

runForever(2)
```
* Output:
<pre>
(base) blrk@rk-lpc:~/python/fun> python runForever.py 
Traceback (most recent call last):
  File "runForever.py", line 7, in <module>
    runForever(2)
  File "runForever.py", line 3, in runForever
    runForever(x)
  File "runForever.py", line 3, in runForever
    runForever(x)
  File "runForever.py", line 3, in runForever
    runForever(x)
  [Previous line repeated 995 more times]
  File "runForever.py", line 2, in runForever
    if x > 0:
RecursionError: maximum recursion depth exceeded in comparison
</pre>
### The Costs and Benefits of Recursion
* Python virtual machine, must devote some overhead to recursive function calls. 
* At program startup, the PVM reserves an area of memory named a call stack. For each call of a function, the PVM must allocate on the call stack a small chunk of memory called a stack frame. 
* In that frame the system places the values of the arguments and the return address for the particular function call.
* Space for the function call’s return value is also reserved in its stack frame. 
* When a call returns or completes its execution, the return address is used to locate the next instruction in the caller’s code, and the memory for the stack frame is deallocated.

***

Ref : Kenneth A. Lambert, Martin Osborne, “Fundamentals of Python: First Programs, Cengage Learning”, second edition, 2018, ISBN 13:978-1337560092