### File handling

***

### create a file with some contents 
<pre>
(base) blrk@rk-lpc:~/python-class/files> cat data.txt 
I am blrk
I am an CS engineer
Working in KITS
I like cloud sysadmin python etc
</pre>
### Read a file
<pre>
f = open("data.txt",'r')
print(f.read())
f.close()

(base) blrk@rk-lpc:~/python-class/files> python file1.py 
I am blrk
I am an CS engineer
Working in KITS
I like cloud sysadmin python etc
</pre>
### Read specific data (no of chars)
<pre>
f = open("data.txt",'r')
print(f.read(10))
f.close()

(base) blrk@rk-lpc:~/python-class/files> python file2.py 
I am blrk
</pre>


