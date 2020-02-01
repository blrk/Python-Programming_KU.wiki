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

### Length of List
<pre>
>>> len(list1)
5
>>> len(list3)
10
>>> len(fruits)
3
</pre>

### Accessing list
<pre>
>>> fruits[0]
'apple'
>>> fruits[1:3]
['orange', 'mango']
</pre>

### concat and equality
<pre>
>>> list1
[1, 2, 3, 4, 5]
>>> list2
[1, 2, 3, 4]
>>> list1 == list2
False

>>> list2 = list2 + [5]
>>> list2
[1, 2, 3, 4, 5]
>>> list1 == list2
True

>>> 2 in list2
True
</pre>

### Replacing an Element in a List
<pre>
>>> list2[3] = -1
>>> list2
[1, 2, 3, -1, 5]

>>> list2[0:2] = [-2, -3 , -9]
>>> list2
[-2, -3, -9, 3, -1, 5]
</pre>

### playing with strings
<pre>
>>> sentence = "apple orange mango kiwi"
>>> fruits = sentence.split()
>>> fruits
['apple', 'orange', 'mango', 'kiwi']

>>> i = 0
>>> while i < len(fruits):
...     fruits[i] = fruits[i].upper()
...     i = i + 1
... 
>>> fruits
['APPLE', 'ORANGE', 'MANGO', 'KIWI']
</pre>

### list methods 
<pre>
>>> numbers = list(range(7))
>>> numbers
[0, 1, 2, 3, 4, 5, 6]
>>> numbers.pop()
6
>>> numbers
[0, 1, 2, 3, 4, 5]

>>> numbers.pop(3)
3
>>> numbers
[0, 1, 2, 4, 5]

>>> numbers.insert(3,-9)
>>> numbers
[0, 1, 2, -9, 4, 5]
>>> numbers.append(-8)
>>> numbers
[0, 1, 2, -9, 4, 5, -8]
>>> mynum = [99,98,97]
>>> mynum
[99, 98, 97]
>>> numbers.extend(mynum)
>>> numbers
[0, 1, 2, -9, 4, 5, -8, 99, 98, 97]
</pre>

### searching a list
<pre>
>>> numbers
[0, 1, 2, -9, 4, 5, -8, 99, 98, 97]
>>> element = -8
>>> element in numbers
True
>>> numbers.index(element)
6

>>> if element in numbers:
...     print(numbers.index(element))
... else:
...     print("element not available")
... 
6
</pre>

### Sorting a List
<pre>
>>> numbers
[0, 1, 2, -9, 4, 5, -8, 99, 98, 97]
>>> numbers.sort()
>>> numbers
[-9, -8, 0, 1, 2, 4, 5, 97, 98, 99]
</pre>

### Mutator Methods and the Value None
* Mutator  --> only to modify the internal state
<pre>
>>> numbers = [0, 1, 2, -9, 4, 5, -8, 99, 98, 97]
>>> numbers
[0, 1, 2, -9, 4, 5, -8, 99, 98, 97]
>>> numbers = numbers.sort()
>>> numbers
</pre>

### Aliasing and Side Effects 
<pre>
>>> list1 = list(range(5))
>>> list2 = list1
>>> list2
[0, 1, 2, 3, 4]
>>> list2.append(9)
>>> list1
[0, 1, 2, 3, 4, 9]
</pre>

### Tuples 
* tuple is immutable
<pre>
>>> fruit = ("apple", "orange")
>>> meat = ("mutton", "chicken")
>>> fruit
('apple', 'orange')
>>> meat
('mutton', 'chicken')
>>> eat = fruit + meat
>>> eat
('apple', 'orange', 'mutton', 'chicken')
</pre>

### Some special operations
<pre>
>>> list=[2]*2
>>> l1=[2]*2
>>> l1
[2, 2]
>>> l1=[[2]*2]
>>> l1
[[2, 2]]
>>> l1=[[2]*2]*3
>>> l1
[[2, 2], [2, 2], [2, 2]]
>>> l1[0]
[2, 2]
>>> l1[1]
[2, 2]
>>> l1[2]
[2, 2]
>>> l1=[[2]*3]*4
>>> l1
[[2, 2, 2], [2, 2, 2], [2, 2, 2], [2, 2, 2]]
>>> l1[1][3]=9
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list assignment index out of range
>>> l1[1][2]=9
>>> l1
[[2, 2, 9], [2, 2, 9], [2, 2, 9], [2, 2, 9]]
</pre>