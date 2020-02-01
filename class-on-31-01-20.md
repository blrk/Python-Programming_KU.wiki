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

### Using multiple readline()
<pre>
f = open("data.txt",'r')
print(f.readline())
print(f.readline())
f.close()

(base) blrk@rk-lpc:~/python-class/files> python file3.py 
I am blrk

I am an CS engineer
</pre>

### Read the content of file using looping
<pre>
f = open("data.txt",'r')
while True:
    data = f.readline()
    if data == "":
        break
    else:
        print(data)
f.close()

(base) blrk@rk-lpc:~/python-class/files> python file4.py 
I am blrk

I am an CS engineer

Working in KITS

I like cloud sysadmin python etc
</pre>

### Write a multi line string in a file
<pre>
f = open("mydata.txt",'w')
f.write("this is my first line\n this is my 2nd line")
f.close()

(base) blrk@rk-lpc:~/python-class/files> cat mydata.txt 
this is my first line
 this is my 2nd line
</pre>

### Write numbers into file
<pre>
import random
f = open("numbers.txt",'w')
for i in range(1,10):
    n = random.randint(1,10)
    f.write(str(n) + "\n")
f.close()
# reading
f = open("numbers.txt",'r')
s = 0
for data in f:
    n = data.strip() # remove the new line char 
    s = s + int(n)
print("sum is:",s)
f.close()

(base) blrk@rk-lpc:~/python-class/files> cat numbers.txt 
3
8
2
4
1
7
5
1
5

(base) blrk@rk-lpc:~/python-class/files> python file6.py 
sum is: 41
</pre>
