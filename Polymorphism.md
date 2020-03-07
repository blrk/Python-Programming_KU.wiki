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