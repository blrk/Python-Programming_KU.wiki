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

### using spilt() function to remove spaces and separate as words
<pre>
(base) blrk@rk-lpc:~/python-class/files> cat num.txt 
1 2 3 4 5

# reading
f = open("num.txt",'r')
s = 0
for data in f:
    mylist = data.split()
    for n in mylist:
        num = int(n)
        s = s + num
print("sum is:",s)
f.close()

(base) blrk@rk-lpc:~/python-class/files> python file7.py 
sum is: 15
</pre>

### Working with Lists
* list is s group of values
<pre>
>>> list1 = [1,2,3,4,5]
>>> list1
[1, 2, 3, 4, 5]

>>> list2 = list(range(1,5))
>>> list2
[1, 2, 3, 4]
>>> list3 = list(range(0,10))
>>> list3
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

>>> fruits = ["apple", "orange", "mango"]
>>> fruits
['apple', 'orange', 'mango']
</pre>