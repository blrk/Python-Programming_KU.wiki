### What is pickling?
* It is used for serializing and de-serializing Python object structures
* otherwise called as called marshalling or flattening. 
* Serialization is the process of converting an object in memory to a byte stream that can be stored on disk or sent over a network for later reference.
### When to do pickling?
* When your applications need to refer the data later. 
* program's state data can be saved to disk
* Machine learning algorithms state is another usecase
### What kind of data can be pickled?
* Dictionaries, Tuples, lists, sets
* Boolean, float int
* strings 
* Complex numbers 
### What is Unpickling?
* loading a pickled file back into a Python program
### Pickling and Unpickling - Demo
```python
import pickle

#pickling

person = {"id": 101, 
        "name": "blrk"
        }

f1 = open("demo-pickle",'wb') # w - write, b - binary
pickle.dump(person, f1) # save the object into the file
f1.close()

# unpickling

f1 = open("demo-pickle", 'rb') # r - read

p1 = pickle.load(f1) # read and stroe the binary value 
f1.close()

print(p1)
```
* Output
<pre>
runfile('/home/blrk/python/operator/pickle-demo.py', wdir='/home/blrk/python/operator')
{'id': 101, 'name': 'blrk'}
</pre>

