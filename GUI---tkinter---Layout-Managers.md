### Layout Manager
* Layout manager is a technique by which the widgets are organized, positioned and aligned properly in tkinter window. 
* The following are the basic layout managers in tkinter.
  * pack
  * grid
  * place
### pack layout manger
* pack is one of the oldest and most used layout manager in Python’s TKInter package. 
* It is very easy to style and place the widgets in an app using this pack() manager.
* pack automatically places the widget in window based upon the space available in the window.
* The **pack()** geometry manager organizes widgets in blocks before placing them in the parent widget. 
### pack Layout manager attributes
* This pack() has few options to use
* side - used to position the widget
  * ```diff 
    - LEFT, RIGHT, TOP, BOTTOM
    ```
* fill - fill option makes the widget  to fill the space a vertically(Y) or horizontally(X).
  * ```diff
    - X, Y, BOTH
    ```
* **padx, pady** – horizontal space and vertical space between the widgets
  * Number of pixels
* **ipadx, ipady** – internal horizontal space and internal vertical space between the label and the border of the widget. 
  * Number of pixels
### Example - Layout Pack using side 
```python
from tkinter import *

win = Tk()
win.title("Testing pack() layout manager")
win.geometry('300x300')

l1 = Label(win, text="Text1", fg='white', bg='blue', font=('Arial',14))
l1.pack(side=LEFT)

l2 = Label(win, text="Text2", fg='white', bg='blue', font=('Arial',14))
l2.pack(side=RIGHT)

l3 = Label(win, text="Text3", fg='white', bg='blue', font=('Arial',14))
l3.pack(side=TOP)

l4 = Label(win, text="Text4", fg='white', bg='blue', font=('Arial',14))
l4.pack(side=BOTTOM)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g5.png" width="300" height="300">

### Example - Layout Pack using fill
```python
from tkinter import *

win = Tk()
win.title("Testing pack() layout manager")
win.geometry('300x300')

l1 = Label(win, text="Text1", fg='white', bg='blue', font=('Arial',14))
l1.pack()

l2 = Label(win, text="Text2", fg='white', bg='red', font=('Arial',14))
l2.pack(fill=X)

l3 = Label(win, text="Text3", fg='white', bg='green', font=('Arial',14))
l3.pack(fill=Y, side=LEFT)

l4 = Label(win, text="Text4", fg='white', bg='orange', font=('Arial',14))
l4.pack(fill=Y, side=RIGHT)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g6.png" width="300" height="300">

### Example - Layout Pack using (padx|pady) and (ipadx|ipady)
```python
from tkinter import *

win = Tk()
win.title("Testing pack() layout manager")
win.geometry('300x300')

l1 = Label(win, text="Text1", fg='white', bg='blue', font=('Arial',14))
l1.pack(padx=10, pady=20)

l2 = Label(win, text="Text2", fg='white', bg='orange', font=('Arial',14))
l2.pack(ipadx=10, ipady=10)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g7.png" width="300" height="300">

### grid() layout
* grid() method is a most popular tkinter geometry layout manager.
* It is used to place the widget in a window and organizes the widget’s positions based on row and column pattern
* options
  * row, column :arrow_right: row index and column index
  * padx, pady :arrow_right: horizontal and vertical space
  * columnspan :arrow_right: to merge two or more columns
  * rowspan :arrow_right: to merge two or more rows
### Grid Layout
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/grid.png" width="500" height="300">

### Basic Grid Example
```python
from tkinter import *


win = Tk()
win.title("Demo layout - Grid")
win.geometry('300x300')

l1 = Label(win, text="Label1", fg='white', bg='blue', font=('Arial',14))
l1.grid(row=0,column=0)
l2 = Label(win, text="Label2", fg='white', bg='orange', font=('Arial',14))
l2.grid(row=1,column=1)
l3 = Label(win, text="Label3", fg='white', bg='blue', font=('Arial',14))
l3.grid(row=2,column=2)

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g8.png" width="300" height="300">

### Grid Attributes
* Column :arrow_right: The column to put widget in. The default column is 0.
* Columnspan :arrow_right: How many columns widget takes up. The default is 1.
* Ipadx :arrow_right: How many pixels to pad widget horizontally inside the widget's borders.
* Ipady :arrow_right: How many pixels to pad widget vertically inside the widget's borders.
* Padx :arrow_right: How many pixels to pad widget horizontally outside the widget's borders.
* Pady :arrow_right: How many pixels to pad widget vertically outside the widget's borders.
* Row :arrow_right: The row to put widget in. The default row is 0, which is the topmost column.
* Rowspan :arrow_right: How many rows the widget takes up. The default is 1.
* Sticky :arrow_right: Specifies how to distribute extra space in the widget cell. When the widget is smaller than the cell, sticky is used to specify which sides and corners of the cell the widget sticks to. The direction is defined by compass directions: N, E, S, W, NE, NW, SE, and SW and zero. Multiple directions can be concatenated for example, NESW make the widget take up the full area of the cell.

### Example - grid()
```python
from tkinter import *

win = Tk()
win.title("Demo layout - Grid")
win.geometry('300x300')

l1 = Label(win, text="Label1", fg='white', bg='blue', font=('Arial',14))
l1.grid(row=0,column=0, padx=3, pady=3)

l2 = Label(win, text="Label2", fg='white', bg='orange', font=('Arial',14))
l2.grid(row=0,column=1, padx=3, pady=3)

l3 = Label(win, text="Label3", fg='white', bg='blue', font=('Arial',14))
l3.grid(row=0,column=2, padx=3, pady=3)

l4 = Label(win, text="Label4", fg='white', bg='blue', font=('Arial',14))
l4.grid(row=1, columnspan=3, padx=3, pady=3, sticky='NESW')

win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g9.png" width="300" height="300">
