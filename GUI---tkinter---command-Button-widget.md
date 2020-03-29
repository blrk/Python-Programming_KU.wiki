### Command Button widget
* Button() method used to create button widget
```python
from tkinter import *

win = Tk()
win.title("demo entry")
win.geometry('300x300')

l1 = Label(win, text="Enter your age", fg='blue', font=('Arial',12))
l1.grid(row=0,column=0, padx=5, pady=5)

t1 = Entry(win)
t1.grid(row=0,column=1, padx=5, pady=5)

b1 = Button(win, text="Show", fg='orange', font=('Arial',12))
b1.grid(row=1, column=1, padx=5, pady=5)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g11.png" width="300" height="300">

### Print the value of the text box in a messagebox
```python
from tkinter import *

def b1Action():
    messagebox.showinfo("Age", message=t1.get())

win = Tk()
win.title("demo entry")
win.geometry('300x300')

l1 = Label(win, text="Enter your age", fg='blue', font=('Arial',12))
l1.grid(row=0,column=0, padx=5, pady=5)

t1 = Entry(win)
t1.grid(row=0,column=1, padx=5, pady=5)

b1 = Button(win, text="Show", fg='orange', font=('Arial',12), command=b1Action)
b1.grid(row=1, column=1, padx=5, pady=5)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g12.png" width="300" height="300">
