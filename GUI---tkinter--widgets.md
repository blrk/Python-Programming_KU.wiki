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

### Label color and font options
```python
from tkinter import *

win = Tk()
win.title("blrk window")
win.geometry('500x500')

l1 = Label(win, text="Hello GUI world!!", fg='green', bg='pink', font=('Arail',50))
l1.pack()

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g3.png" width="300" height="300">

### Displaying Images
* ImageTk.PhotoImage() method can be used to display photo in a tkinter window.
```python
from tkinter import *
from PIL import Image, ImageTk

win = Tk()
win.title("blrk window")
win.geometry('300x300')

img = ImageTk.PhotoImage(Image.open("car.png"))

l1 = Label(image=img)
l1.pack()

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g4.png" width="300" height="300">