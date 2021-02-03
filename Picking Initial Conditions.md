All of SCIGMAs integrated [[algorithms]] operate on the current state of the [[dynamical system]], i.e. they use the current variable and parameter values as starting point. There are several ways for the user to change these values.

## Picking with the Mouse
### Single Point Selection 2D
If [`mode`](mode) is set to `2d`, double clicking anywhere in the graphics window will reset the two currently active [[axis variables/parameters]] based on the location of the double click and print the new values to the [console](ui-elements#the-console). The [cursor](ui-elements#the-cursor) will appear at the new position. If at least one of the axes is currently assigned an expression that is not a variable or a parameter, or `t`, no value is set and the warning  "mouse picking is deactivated" appears.
<img align="center" src="images/Picking2d.png">
### Single Point Selection 3D
In `3d` [`mode`](mode), selecting a new set of initial conditions is picked 
