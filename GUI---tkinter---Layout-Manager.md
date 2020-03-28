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
* The pack() geometry manager organizes widgets in blocks before placing them in the parent widget. 
### pack Layout manager attributes
* This pack() has few options to use
* side - used to position the widget
  * ```diff 
    LEFT, RIGHT, TOP, BOTTOM
    ```
* fill - fill option makes the widget  to fill the space a vertically(Y) or horizontally(X).
  * X, Y, BOTH
* padx, pady – horizontal space and vertical space between the widgets
  * Number of pixels
* ipadx,ipady – internal horizontal space and internal vertical space between the label and the border of the widget. 
  * Number of pixels
```diff
- text in red
+ text in green
! text in orange
# text in gray
```