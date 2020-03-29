### Entry fields
* Entry() method is used to create text box widget.
```python
from tkinter import *

win = Tk()
win.title("demo entry")
win.geometry('300x300')

l1 = Label(win, text="Enter your age", fg='blue', font=('Arial',12))
l1.grid(row=0,column=0, padx=5, pady=5)

t1 = Entry(win)
t1.grid(row=0,column=1, padx=5, pady=5)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g10.png" width="300" height="300">

### Extracting value from Entry box
* textvariable option in Entry() method helps to store the value entered by the user.
```python
from tkinter import *

win = Tk()
win.title("demo entry")
win.geometry('300x300')

l1 = Label(win, text="Enter your age", fg='blue', font=('Arial',12))
l1.grid(row=0,column=0, padx=5, pady=5)

age = IntVar()

t1 = Entry(win, textvariable=age)
t1.grid(row=0,column=1, padx=5, pady=5)

win.mainloop()
```
### Discussion
* **age **is variable defined as int using **IntVar()**
* **textvaraible** is an option, which assigns the user entered value to age
### Type of data and Type of data container
* float - DoubleVar()
* int - IntVar()
* string - StrVar()
