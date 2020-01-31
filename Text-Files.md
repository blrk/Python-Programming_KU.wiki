### What is Text Files
* text file is a software object that stores data on a permanent medium such as a disk, CD, or flash memory

### Text Files and Their Format
* use nay standard editor
* Python programs can output data to a text file
* text file can be viewed as characters, words, numbers, or lines of text, depending on the text file’s format 
* Writing Text to a File
* The key function for working with files in Python is the open() function.
* The open() function takes two parameters; filename, and mode.
* There are four different methods (modes) for opening a file:
<pre>
"r" - Read - Default value. Opens a file for reading, error if the file does not exist
"a" - Append - Opens a file for appending, creates the file if it does not exist
"w" - Write - Opens a file for writing, creates the file if it does not exist
"x" - Create - Creates the specified file, returns an error if the file exists
</pre>

### Read the whole contents of the file
<pre>
f = open("profile.txt", "r")
print(f.read())
</pre>

### Read Only Parts of the File
<pre>
f = open("profile.txt", "r")
print(f.read(5))
</pre>

### Read Lines
<pre>
f = open("profile.txt", "r")
print(f.readline())
</pre>

### Close Files
<pre>
f = open("profile.txt", "r")
print(f.readline())
f.close()
</pre>

### Writing Text to a File
<pre>
f = open("profile.txt", "w")
</pre>

### strip() method
* string method strip to remove the newline
### split() method
* string method split to obtain a list of the strings representing integers