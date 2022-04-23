### Graphics - python
* Graphics is the discipline that underlies the representation and display of geometric shapes in two- and three-dimensional space.
* To help you ease into the world of graphics, this section provides an introduction to a gentler set of graphics operations known as Turtle graphics.
### Overview of Turtle Graphics :turtle:
* Imagine a turtle crawling on a piece of paper with a pen tied to its tail.
* In the context of a computer, of course, the sheet of paper is a window on a display screen, and the turtle is an icon, such as an arrowhead.
* At any given	moment in time, the turtle is located at a specific position in the window.
* This position is specified with (x, y) coordinates. 
* The coordinate system for Turtle graphics is the standard Cartesian system, with the origin (0, 0) at the center of a window.
### attributes of a turtle :turtle:
* Heading : Specified in degrees, the heading or direction increases in value as the turtle turns to the left, or counterclockwise.
* Color : Initially black, the color can be changed.
* Width : This is the width of the line drawn when the turtle moves. The initial width is 1 pixel.
* Down : This attribute, which can be either true or false, controls whether the turtle’s pen is up or down. When true (that is, when the pen is down), the turtle draws a line when it moves. When false (that is, when the pen is up), the turtle can move without drawing a line.
### Turtle Operations
* turtle is an object or instance of Turtle class. 
* Because a turtle is an object, its operations are also defined as methods.
* The Turtle class is defined in the turtle module turtle module needs to be imported in order use turtle graphics
### Creating turtle object :turtle:
* example
```python
import turtle

pen = turtle.Turtle()
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t1.png" width="500" height="500">

### Manipulating a Turtle’s Screen
* Changing background color of window screen
```python
import turtle

pen = turtle.Turtle()
pen.screen.bgcolor('orange')
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t2.png" width="500" height="500">

### Changing direction of turtle	
* turtle.setheading(angle): Sets the orientation of the	turtle to angle.
* common directions in	degrees: 0	(east),	90	(north),	180	(west),	270	(south).
### Changing turtle pen drawing mode
* turtle.up():	Sets	the	pen	state	to	be	up	(not	drawing).
* turtle.down():	Sets	the	pen	state	to	be	down	(drawing).
### Positioning turtle 
* turtle.goto(x,y):	Moves	the	turtle	to	the	specified	coordinates,	drawing	a	straight	line	to the	destination	(x,y)	if	the	pen	is	down,	and	not	drawing	if	the	pen	is	up.	
* turtle.setpos(x, y)
* turtle.setposition(x, y)
### Moving and Drawing
* **Turn turtle left by angle units.**
* turtle.left(angle)
* turtle.lt(angle)
* **Turn turtle right by angle units.**
* turtle.right(angle)
* turtle.rt(angle)
### Moving and Drawing
* **To Move the turtle forward by the specified distance, in the direction the turtle is headed.**
* turtle.forward(distance)
* turtle.fd(distance)
* **Move the turtle backward by distance, opposite to the direction the turtle is headed.**
* turtle.backward(distance)
* turtle.back(distance)
* turtle.bk(distance)
* example
```python
import turtle

pen = turtle.Turtle()
pen.forward(100)
pen.right(90)
pen.backward(100)
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t3.png" width="500" height="500">

*Example-Drawing Square
```python
import turtle

pen = turtle.Turtle()

pen.forward(100) # line 1
pen.left(90) # change direction

pen.forward(100) # line2
pen.left(90) # change direction

pen.forward(100) # line3
pen.left(90) # change direction

pen.forward(100) # line4
pen.left(90) # change direction

turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t4.png" width="500" height="500">

* Example-Drawing Square -using for loop
```python
import turtle

pen = turtle.Turtle()
no_side = 4
for i in range(no_side):
    pen.forward(100)
    pen.left(90)    
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t5.png" width="500" height="500">

### To hide the turtle arrow mark
* To make the turtle arrow mark invisible 
* hideturtle() method can be used
* example
```python
import turtle

pen = turtle.Turtle()
no_side = 4
for i in range(no_side):
    pen.forward(100)
    pen.left(90)
pen.hideturtle() 
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t5.png" width="500" height="500">

### Changing turtle pen color - draw in different colour
* pencolor(color) method is used to change the pen color
* color – color names or RGB values (0,0,0) to (255,255).
* Example
```python
import turtle

pen = turtle.Turtle()

pen.pencolor('blue')
pen.forward(100) # line 1
pen.left(90) # change direction

pen.pencolor('red')
pen.forward(100) # line2
pen.left(90) # change direction

pen.pencolor('yellow')
pen.forward(100) # line3
pen.left(90) # change direction

pen.pencolor('orange')
pen.forward(100) # line4
pen.left(90) # change direction

turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t6.png" width="500" height="500">

### To fill color
* The following methods used to fill colors
* fillcolor() – to set the filling color
* begin_fill() – to start filling color
* end_fill()  - to end filling color
* example
```python
import turtle

pen = turtle.Turtle()

no_side = 4
pen.fillcolor('blue')
# RGB fill color (255,23,45)
pen.begin_fill()
for i in range(no_side):
    pen.forward(100)
    pen.left(90)
pen.end_fill()
pen.hideturtle() 
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t7.png" width="500" height="500">

### Drawing a Circle
* circle() method needs to be used
* example
```python
import turtle 

pen = turtle.Turtle()
pen.fillcolor("#EBCDEF") #hex color code
pen.begin_fill()
pen.circle(100)
pen.end_fill()
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t8.png" width="500" height="500">

### Drawing Star
* example
```python
import turtle

st = turtle.Turtle()
st.pencolor("orange")
st.fillcolor("yellow")
st.begin_fill()
for i in range(5):
    st.forward(200)
    st.right(144)
st.end_fill()
st.hideturtle()
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t9.png" width="500" height="500">

### Create some interesting design
```python
import turtle

des = turtle.Turtle()
des.pencolor("yellow")
for i in range(200):
    des.forward(200)
    des.left(137)
des.hideturtle()
turtle.done()
```
* output

<img src="https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/op/t10.png" width="500" height="500">

