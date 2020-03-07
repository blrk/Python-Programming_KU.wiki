### Operator Overloading in Python
*  giving extended meaning to an operator beyond it's predefined operational meaning.
* Look at the following example, how operator '+' is used in different ways
```python
# add 2 numbers
print(1 + 2) 
  
# concatenate two strings 
print("Karunya"+"Welcomes")  
  
# Multiply two numbers 
print(3 * 4) 
  
# Repeat the String 
print("Yeah "*4) 
```
* output
<pre>
3
KarunyaWelcomes
12
Yeah Yeah Yeah Yeah
</pre>
### Why overloading is needed?
* Let us consider that we have two objects which are a physical representation of a class (complex number) and we have to add two objects with binary ‘+’ operator it throws an error, because compiler don’t know how to add two objects. 
* Hence, we define a method for an operator and that process is called operator overloading. 
* We can overload all existing operators but we can’t create a new operator. 
### Operator overloading in python
* Python provides some special function or magic function that is automatically invoked when it is associated with that particular operator. 
* For example, when we use + operator, the magic method __add__ is automatically invoked in which the operation for + operator is defined.
### Overloading binary + operator in Python 
```python
class Complex:
    def __init__(self, x, y):
        self.real = x
        self.imag = y
    
    def ShowComplex(self):
        print(self.real, "+", self.imag,"i")
        
    def __add__(self, t):
        r = Complex(0,0) # temporary object
        r.real = self.real + t.real
        r.imag = self.imag + t.imag
        return r
        
c1 = Complex(10,2) 
c2 = Complex(5,3)
c3 = Complex(0,0) # create an object with no values to store the result
c3 = c1 + c2 # call the magic method __add__
c1.ShowComplex()
c2.ShowComplex()
c3.ShowComplex()
```
* output
<pre>
runfile('/home/blrk/python/operator/plus-oper.py', wdir='/home/blrk/python/operator')
10 + 2 i
5 + 3 i
15 + 5 i
</pre>
### Overloading comparison operators in Python
```python
class Number:
    def __init__(self, x):
        self.x = x # self.x is member of the class and x is passed value to init      
        
    def __gt__(self, t):
        if self.x > t.x:
            return True
        else:
            return False
n1 = Number(10)
n2 = Number(20)

if (n1 > n2):
    print("n1 is greater")
else:
    print("n2 is greater")
```
* output
<pre>
runfile('/home/blrk/python/operator/gt-oper.py', wdir='/home/blrk/python/operator')
n2 is greater
</pre>        
### List of Binary operators
<table>
<tbody>
<tr>
<td><b>OPERATOR</b></td>
<td><b>MAGIC METHOD</b></td>
</tr>
<tr>
<td>+</td>
<td>__add__(self, other)</td>
</tr>
<tr>
<td>-</td>
<td>__sub__(self, other)</td>
</tr>
<tr>
<td>*</td>
<td>__mul__(self, other)</td>
</tr>
<tr>
<td>/</td>
<td>__truediv__(self, other)</td>
</tr>
<tr>
<td>//</td>
<td>__floordiv__(self, other)</td>
</tr>
<tr>
<td>%</td>
<td>__mod__(self, other)</td>
</tr>
<tr>
<td>**</td>
<td>__pow__(self, other)</td>
</tr>
</tbody>
</table>

### Comparison Operators
<table>
<tbody>
<tr>
<td><b>OPERATOR</b></td>
<td><b>MAGIC METHOD</b></td>
</tr>
<tr>
<td><</td>
<td>__lt__(self, other)</td>
</tr>
<tr>
<td>></td>
<td>__gt__(self, other)</td>
</tr>
<tr>
<td><=</td>
<td>__le__(self, other)</td>
</tr>
<tr>
<td>>=</td>
<td>__ge__(self, other)</td>
</tr>
<tr>
<td>==</td>
<td>__eq__(self, other)</td>
</tr>
<tr>
<td>!=</td>
<td>__ne__(self, other)</td>
</tr>
</tbody>
</table>

### Assignment Operators 
<table>
<tbody>
<tr>
<td><b>OPERATOR</b></td>
<td><b>MAGIC METHOD</b></td>
</tr>
<tr>
<td>-=</td>
<td>__isub__(self, other)</td>
</tr>
<tr>
<td>+=</td>
<td>__iadd__(self, other)</td>
</tr>
<tr>
<td>*=</td>
<td>__imul__(self, other)</td>
</tr>
<tr>
<td>/=</td>
<td>__idiv__(self, other)</td>
</tr>
<tr>
<td>//=</td>
<td>__ifloordiv__(self, other)</td>
</tr>
<tr>
<td>%=</td>
<td>__imod__(self, other)</td>
</tr>
<tr>
<td>**=</td>
<td>__ipow__(self, other)</td>
</tr>
</tbody>
</table>

### Unary Operators
<table>
<tbody>

<tr>
<td><b>OPERATOR</b></td>
<td><b>MAGIC METHOD</b></td>
</tr>

<tr>
<td>-</td>
<td>__neg__(self, other)</td>
</tr>

<tr>
<td>+</td>
<td>__pos__(self, other)</td>
</tr>

<tr>
<td>~</td>
<td>__invert__(self, other)</td>
</tr>

</tbody>
</table>