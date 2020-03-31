### How to use different message boxes?
```python
from tkinter import *

def b1Action():
    if t1.get() == "admin" and t2.get() =="password":
        messagebox.showinfo(title="Login", message="Login success")
        win.destroy()
    else:
        messagebox.showerror(title="Error", message="Invalid username/password")

def b2Action():
    res = messagebox.askokcancel(title="Login", message="Do you want to close the login screen")
    if res == True:
        win.destroy()
        
win = Tk()
win.title("Login")
win.geometry('400x150')

l1 = Label(win, text="Username", fg='blue', font=('Arail',16))
l1.grid(row=0,column=0, padx=5, pady=5)
l2 = Label(win, text="Password", fg='blue', font=('Arail',16))
l2.grid(row=1,column=0, padx=5, pady=5)

t1 = Entry(win, font=('Arail',16))
t1.grid(row=0,column=1, padx=5, pady=5)
t2 = Entry(win, font=('Arail',16), show='*')
t2.grid(row=1,column=1, padx=5, pady=5)

b1 = Button(win, text="Login", fg='blue', font=('Arail',16), command=b1Action)
b1.grid(row=2,column=1, padx=5, pady=5, sticky=W)
b2 = Button(win, text="Cancel", fg='blue', font=('Arail',16), command=b2Action)
b2.grid(row=2,column=1, padx=5, pady=5, sticky=E)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g13.png" width="300" height="300">