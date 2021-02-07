The SCIGMA user interface usually has two windows, as shown in the image below. The bigger one is the [graphics window](ui-elements#the-graphics-windows), the second one is a window with the [Python session](ui-elements#the-python-console) from which SCIGMA was started:

<img src="images/UiElements.png">

## The Graphics Window(s)
The central part of the graphics window is taken up by a diagram of the phase space and/or parameter space of the [dynamical system](equation-systems). There is a [coordinate system](ui-elements#the-coordinate-system) in [`2d`](2d) or [`3d`](3d). If no [graph](graphs) is currently selected, there is also a visible [cursor](ui-elements#the-cursor). In the top right corner, there is a number of icons representing minimized [information panels](ui-elements#the-panels) that give you information about the current equation system, as well as all kinds of numerical and graphic settings. In the bottom left corner, there is a [console](ui-elements#the-console) at which you can enter equations and [commands](reference#commands-and-settings), as well as adjust and query the [settings](reference#commands-and-settings).

Closing a graphics window (equivalent to the [`quit`](quit) command) will not directly end the Python session. New / additional graphics windows can be opened with the [`new`](new) command.  

### The Coordinate System
In [`2d`](2d) mode, SCIGMA shows a quadratic box centred in the window. At the bottom, there is a linear scale showing the current range of the expression assigned to the [[x-axis]]. At the left, there is a linear scale showing the current range of the expression assigned to the y axis. These scales are interactive and may be used for [shifting and scaling the viewing volume](viewing-transformations).

### The Cursor
### The Panels
#### The Equation Panel
#### The Value Panel
### The Console
## The Python Console