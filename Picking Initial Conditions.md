All of SCIGMAs integrated [[algorithms]] operate on the current state of the [[dynamical system]], i.e. they use the current variable and parameter values as starting point. There are several ways for the user to change these values.

## Picking with the Mouse
### Single Point Picking 2D
If [`mode`](mode) is set to `2d`, double clicking anywhere in the graphics window resets the two currently active [[axis variables/parameters]] based on the location of the double click and print the new values to the [console](ui-elements#the-console). The [cursor](ui-elements#the-cursor) will appear at the new position. If at least one of the axes is currently assigned an expression that is not a variable or a parameter, or `t`, no value is set and the warning  `mouse picking is deactivated` appears.

<img align="center" width=350 src="images/PickingSingle2d.png">

### Single Point Picking 3D
If [`mode`](mode) is set to `3d`, picking a new initial point requires two double clicks. The first double click selects the user's current line of sight into the screen. Now, the user can [[rotate]] the coordinate system and, by moving the mouse without pressing any button, slide the point along the previously established line of sight:

<img align="middle" width=350 src="images/PickingSingle3d.png">

Double clicking a second time selects the values for the three currently active axis variables/parameters based on the location of the sliding point. A right click cancels the whole operation [[really?]].

### Multiple Point Selection
Holding the ´ctrl´-key while double clicking to select an initial point will keep the current point and add another point to the set of initial conditions. This can be done repeatedly. Subsequent commands like [`plot`](plot) will then act on all selected points simultaneously:

<img align="left" width=350 src="images/PickingMulti1.png"><img align="right" width=350 src="images/PickingMulti2.png">




