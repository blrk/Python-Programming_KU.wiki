### widgets in tkinter  window
* widgets are small GUI components that can be placed in windows, which enables the user the to interact with the application.
### Creating Label
* example
```python
from tkinter import *

win = Tk()
win.title("blrk window")
win.geometry('300x300')

l1 = Label(win, text="Hello GUI world!!")
l1.pack()

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g2.png" width="300" height="300">
