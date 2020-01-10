# What strings are in python
* string is a data structure
* data structure > is a compound unit that possess different smaller pieces of data
* string is a sequence of zero or more characters
* while developing a program, the programmer need to be aware of different properties of the string such as length, positions of the characters in a string etc.
* positions of a string’s characters are numbered from 0, on the left, to the length of the string minus 1, on the right.
![](https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/str/strmem.png)

### The Subscript Operator
* can access any of the characters in a string
* just want to inspect one character at a given position without visiting them all
<pre>
>>> str1="karunya"
>>> str1[0]
'k'
>>> str1[5]
'y'
>>> str1[8]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: string index out of range
>>> 
</pre>
### Slicing for Substrings
* Python’s subscript operator to obtain a substring through a process called slicing. 
* To extract a substring, the programmer places a colon ( : ) in the subscript. 
* An integer value can appear on either side of the colon
<pre>
>>> str1="Karunya University"
>>> str1[:4]
'Karu'
>>> str1[4:]
'nya University'
>>> str1[8:]
'University'
>>> str1[8:20]
'University'
>>> str1[8:17]
'Universit'
>>> str1[8:18]
'University'
>>> str1[8:20]
'University'
</pre>
### Finding the length of a string
<pre>
len(string)
</pre>
* It takes string as the parameter.
* It returns an integer which is the length of the string.
<pre>
>>> str1
'Karunya University'
>>> len(str1)
18
</pre>
### Task
<pre>
Assume that the variable str1 refers to the string “Karunya University Welcomes you”. Write the values of the following expressions:
</pre>
* data[2]
* data[-1]
* len(data)
* data[0:8]
<pre>
Assume that the variable data refers to the string “Karunya University Welcomes you”. Write the expressions that perform the following tasks:
</pre>
* Extract the substring “Univ” from str1
* Truncate the extension “ya” from str1
* Extract the character at the middle position from str1
<pre>
Assume that the variable myString refers to a str1. Write a code segment that uses a loop to print the characters of the string in reverse order.
</pre>
### Testing for a Substring with the in Operator
* you might want to separate filenames with a .php extension
* a slice can be used for this but
* in operator in python is more simpler
* When used with strings, the left operand of in is a target substring, and the right operand is the string to be searched. 
* The operator in returns True if the target string is somewhere in the search string, or False otherwise. 
* The next code segment shown below traverses a list of filenames and prints just the filenames that have a .php
extension
<pre>
>>> myFiles = ["index.php", "data.txt", "emp.exe","login.php","print_employee.php"]
>>> for filename in myFiles:
...     if ".php" in filename:
...             print(filename)
... 
</pre>
* output 
<pre>
index.php
login.php
print_employee.php
</pre>

### Task
<pre>
Assume that the variable myString refers to a string "Help Others". Write a code seg-
ment that uses a loop to print the characters of the string in reverse order.
</pre>

