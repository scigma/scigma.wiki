This is an overview on how to change the way variables, parameters or other interesting quantities of the [equation system](equation-systems) are displayed in SCIGMA. This includes selecting suitable quantities for display, changing the region of visible values and changing the perspective.

## Types of Coordinate Systems
SCIGMA offers four different [coordinate systems](ui-elements#the-coordinate-system) with different types of axes. Switching between these types is done with the [`axes`](axes) setting, which has the following possible values:
* `xy` for a two dimensional coordinate system
<img src="images/xy.png" width=250>

* `xyc` for a two dimensional coordinate system with a color gradient representing a third axis 
<img src="images/xyc.png" width=250>

* `xyz` for a three dimensional coordinate system
<img src="images/xyz.png" width=250>

* `xyzc` for a three dimensional coordinate system with a color gradient representing a fourth axis.
<img src="images/xyzc.png" width=250>

The [`3d`](3d) command switches from `xy` to `xyz` and from `xyc` to `xyzc`, respectively. The [`2d`](2d) command does the opposite.

## Axis Expressions and Ranges
The last image above was created with these commands:
````
# define dynamical equations for helix
x' = -y
y' = x
z' = 1
# set initial condition and iterate
x = 1
p 1000
z t
c t
axes xyzc
# adjust scaling of spatial dimensions and color gradient for optimal display
fit
````
In the code above, `z t` and `c t` signify that both the z-axis and the color gradient should display the time dimension (using the abbreviations for the [`zexpr`](zexpr) and [`cexpr`](cexpr) commands, respectively). The [`fit`](fit) command adjusts the ranges of both the spatial dimensions and the color gradient such that the displayed [[graph]] is optimally scaled.

Instead of simply displaying a variable, parameter or time, it is possible to use more complicated expressions: 
````
x x*y
c sin(10*t)
````
Note that, for such expressions, the [`fit`](fit) command will not work any more. Instead, the commands [`xrange`](xrange), [`yrange`](yrange), [`zrange`](zrange) and [`crange`](crange) may be used to rescale the display:
````
crange -1 1
````
The resulting image after entering the last three lines will be this:

<img src="images/xyzc_transformed.png" width=250>

## Mouse Navigation
Another to adjust the view is with the mouse:

### Scaling
* Scrolling with the mouse wheel zooms in and out equally for all axes.
* Scrolling with the mouse wheel while hovering over an axis of the coordinate system, such that it is highlighted, scales along this axis.

### Shifting
* Dragging the mouse (left button down) while holding the `shift` key moves the currently visible region of phase/parameter space along the horizontal and vertical screen axes. 
* Dragging the mouse (left _and_ right button down) while holding the `shift` key moves the currently visible region of phase/parameter space along the line of sight of the user (only with [`3d`](3d) projection).  
* Dragging the mouse (left button down) while hovering over an axis of the coordinate system, such that it is highlighted, shifts the currently visible region of phase/parameter space along this axis.   

### Rotating
Rotating the coordinate system is only available when the [`3d`](3d) projection is active.
* Dragging the mouse (left button down) rotates the coordinate system around the center of the currently visible region of phase/parameter space. The rotation axis is chosen perpendicular to the movement of the mouse pointer.
* Dragging the mouse (left _and_ right button down) rotates the coordinate system around the line of sight of the user.

   

