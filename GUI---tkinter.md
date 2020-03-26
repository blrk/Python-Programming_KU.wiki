### What is GUI?
* Most modern computer software employs a Graphical User Interface or GUI.
* A GUI displays text as well as small images (called icons) that represent objects such as labels, title bar, entry fields, images, list box, command buttons, and drop-down menus.

### Ways to interact with Python Application Programs
* Terminal
* GUI
### Terminal-Based Programs
* The terminal-based program displays a menu of command options.
* Drawbacks 
  * The user must wait for the command menu to be displayed again.
  * Not User friendly
### GUI-Based Programs
* The GUI-based program displays a window that contains various interactive graphical components, also called as widgets.
* Advantages
  * More user friendly
### Event-Driven Programming
* GUI-based program opens a window and waits for the user to manipulate window widgets with the mouse.
* This type of software system is event-driven, and the type of programming used to create it is called event-driven programming.
### Model-View-Controller(MVC) pattern
* Model:
  * Data – typically a database data
* View:
  * GUI widgets such as Entry, Label, Message Box, etc
* Controller:
  * Logic which coordinates between View and Model
  * need to know more about MVC [Click here](https://hackernoon.com/beginners-guide-to-ruby-on-rails-mvc-model-view-controller-pattern-4z19196a)
### Creating GUI Based Program
* GUI based application can be created by using tkinter module.
* tkinter.Tk() or Tk() enables you to create window
* In order to use most of the functions of tkinter, you will have to import with *
* Example
```python
from tkinter import *
```
### Creating my first Window
* title() method used to specify Title Message for the window.
* geometry() method helps to adjust the size(width,height) of the window.
* mainloop() method display the window until you close it.
```python
from tkinter import *

win = Tk()
win.title("my first window")
win.geometry("300x300")
win.mainloop()
```
* output
<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/g1.png" width="300" height="300">

### Want to create controls in your window?
* Refer this [Link](https://github.com/blrk/18CS2068-Python-Programming-Batch4/wiki/GUI---tkinter--widgets)