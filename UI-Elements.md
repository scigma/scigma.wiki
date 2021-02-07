The SCIGMA user interface usually has two windows, as shown in the image below. The bigger one is the [graphics window](ui-elements#the-graphics-windows), the second one is a window with the [Python session](ui-elements#the-python-console) from which SCIGMA was started:

<img src="images/UiElements.png">

## The Graphics Window(s)
The central part of the graphics window is taken up by a diagram of the phase space and/or parameter space of the [dynamical system](equation-systems). There is a [coordinate system](ui-elements#the-coordinate-system) in [`2d`](2d) or [`3d`](3d). If no [graph](graphs) is currently selected, there is also a visible [cursor](ui-elements#the-cursor). In the top right corner, there is a number of icons representing minimized [information panels](ui-elements#the-panels) that give you information about the current equation system, as well as all kinds of numerical and graphic settings. In the bottom left corner, there is a [console](ui-elements#the-console) at which you can enter equations and [commands](reference#commands-and-settings), as well as adjust and query the [settings](reference#commands-and-settings). 

Mouse moving/dragging/scrolling in the graphics window will influence the current [viewing transformation](viewing-transformations#mouse-navigation).

Closing a graphics window (equivalent to the [`quit`](quit) command) will not directly end the Python session. New / additional graphics windows can be opened with the [`new`](new) command.  

### The Coordinate System
In [`2d`](2d) projection mode, SCIGMA shows a coordinate system with two axes: At the bottom, there is a linear scale with the [current range](xrange) of the [expression assigned to the x-axis](xexpr). At the left, there is a linear scale showing the [current range](yrange) of the [expression assigned to the y-axis](yexpr). These scales are interactive and may be used for [shifting and scaling the viewing volume](viewing-transformations#mouse-navigation).

In [`3d`](3d) projection mode, SCIGMA shows a coordinate system with three axes. Compared to [`2d`](2d) mode, there is an additional perpendicular linear scale showing the [current range](zrange) of the [expression assigned to the z-axis](zexpr). Like the x and y scale, this scale is interactive and may be used for [shifting and scaling the viewing volume](viewing-transformations#mouse-navigation).  

Note that SCIGMA puts the current middle of the x and y (and z) ranges in the center of the window, rather than the origin. In [`3d`](3d) projection mode, this leads to occasional "jumps" of the coordinate system's display location when it is [rotated](viewing-transformations#rotating). 

### The Cursor
The cursor is visualized by a crosshair or a collection of crosshairs. It indicates the current set of [initial conditions](picking-initial-conditions) SCIGMA will start from when running any [[algorithm]]. Its current location can be retrieved with the [`where`](where) command. If a graph is selected, the cursor is not shown (the [`where`](where) command will still work, though). In this case, the [`which`](which) command prints the name of the selected graph.
 
### The Panels
#### The Equation Panel
#### The Value Panel
### The Console
## The Python Console
Whenever a SCIGMA session is started from a Python session with
```python
import scigma
```
or 
```python
from scigma import *
```
the Python prompt remains responsive. Almost any [command](reference#commands-and-settings) that is available at the console in the graphics window comes with a very similar version in Python syntax. Using the regular console or the Python console has the same effect in the graphics window. Some commands (like [`evals`](evals)) return a value in the Python version. This may be useful for [[exchanging data]] between SCIGMA and other software for further processing. Also, more [[advanced scripting]] may require features like loops and arrays, which are not available otherwise.  
