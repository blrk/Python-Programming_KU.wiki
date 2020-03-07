### What is Polymorphism?
* same function name (but different signatures) being uses for different types.
* builtin polymorphism 
* look at the following examples
```python
len("hello world!")
Out[38]: 12

len(["apple","orange","kiwi"])
Out[39]: 3
```
### function polymorphism 
```python
def add(x, y):
    return x + y

print(add(10,20)) # add two numbers
print(add("hello", " World")) # concat 2 strings
```
* output
<pre>
runfile('/home/blrk/python/poly/fun-poly.py', wdir='/home/blrk/python/poly')
30
hello World
</pre>
### Ploymorphism using classs, objects and functions
```python
class Circle:
    def draw(self):
        print("Draw a cricle")
        
class Rectangle:
    def draw(self):
        print("Draw a rectangle")
        
def select(obj):
    obj.draw()
    
c = Circle()
r = Rectangle()

select(c)
select(r)
```
* output
<pre>
runfile('/home/blrk/python/poly/obj-poly.py', wdir='/home/blrk/python/poly')
Draw a cricle
Draw a rectangle
</pre>
### polymorphism in inheritance hierarchy - (overriding method) - hierarchical inheritance 
```python
class Shape:
    def draw(self):
        print("draw a shape")
        
class Circle (Shape):
    def draw(self): # based class method overridden
        print("Draw a circle")
        
class Rectangle(Shape):
    def draw(self):# based class method overridden
        print("Draw a rectangle")
        
obj = Rectangle()
obj.draw()

obj = Circle()
obj.draw()

obj = Shape()
obj.draw()
```
* output
<pre>
runfile('/home/blrk/python/poly/inher-poly.py', wdir='/home/blrk/python/poly')
Draw a rectangle
Draw a circle
draw a shape
</pre>
