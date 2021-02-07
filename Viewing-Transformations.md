## Types of Coordinate Systems
[coordinate system](ui-elements#the-coordinate-system)

## Axis Expressions and Ranges
If the current projection is three-dimensional (see axes option and the 2d/3d commands), you can rotate the viewing volume by pressing the left mouse button somewhere over an empty region of the graphics window and dragging the mouse.


## Mouse Navigation
### Rotating
Rotating the coordinate system is only available when the [`3d`](3d) projection is active.
* Dragging the mouse (left button down) rotates the coordinate system around the center of the currently visible region of phase/parameter space. The rotation axis is chosen perpendicular to the movement of the mouse pointer.
* Dragging the mouse (left _and_ right button down) also rotates the coordinate system around the center of the currently visible region of phase/parameter space. However, the rotation axis is the line of sight.

### Shifting
* Dragging the mouse (left button down) while holding the `shift` key moves the currently visible region of phase/parameter space along the horizontal and vertical screen axes. 
* Dragging the mouse (left _and_ right button down) while holding the `shift` key moves the currently visible region of phase/parameter space along the line of sight of the user (only with [`3d`](3d) projection).  
* Dragging the mouse (left button down) while hovering over an axis of the coordinate system, such that it is highlighted, shifts the currently visible region of phase/parameter space along this axis.      

### Scaling
* Scrolling with the mouse wheel zooms in and out equally for all axes.
* Scrolling with the mouse wheel while hovering over an axis of the coordinate system, such that it is highlighted, scales along this axis.