<img align="right" src="images/StyleSettings.png">

The `marker.size` setting determines the size of the point sprite (in pixels) that is used to display the current state in phase space if [`point.style`](point.style) is set to `none` for a computation, or if the [`replay`](replay) command is used (with the value that was active when the original [[graph]] was created). The `marker.size` setting also determines the size with which any special points (i.e. [[fixed points]] and [[bifurcation points]]) will be displayed.  
 
##### Default value: 
`16.0`
##### Usage at the [console](ui-elements#the-console):
`marker.size` _print current value_ <br>
`marker.size 25` _set new value (positive floating-point values only)_

##### Affects these commands:
[`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `marker.size` setting is introduced in [style.py](../tree/master/scigma/style.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
size = scigma.options.get("marker.size")
# set new value
scigma.options.set("marker.size", 10.5);
```
##### Related Settings:
[`color`](color), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style), [`style`](style)