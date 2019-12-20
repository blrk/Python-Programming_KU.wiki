# What strings are in python
* string is a data structure
* data structure > is a compound unit that possess different smaller pieces of data
* string is a sequence of zero or more characters
* while developing a program, the programmer need to be aware of different properties of the string such as length, positions of the characters in a string etc.
* positions of a string’s characters are numbered from 0, on the left, to the length of the string minus 1, on the right.
![](https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/str/strmem.png)

# The Subscript Operator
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

