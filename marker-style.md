<img align="right" src="images/MarkerStyleSettings.png">

The `marker.style` setting determines the point sprite that is used to display the current state in phase space if [`point.style`](point.style) is set to `none` for a computation. The same point sprite is also used for the current point during a [`replay`](replay), (but with the value that was active when the original [[graph]] was created.  
 
##### Default value: 
`star`
##### Usage at the [console](ui-elements#the-console):
`marker.style` _print current value_ <br>
`marker.style <new marker.style>` _set new value_

Here, `marker.style` must be one of:
  * dot
  * plus
  * cross
  * ring
  * rdot
  * rplus
  * rcross
  * quad
  * qdot
  * qplus
  * qcross
  * hash
  * star
  * crosshair
  * none

##### Affects these commands:
[`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `marker.style` setting is introduced in [style.py](../tree/master/scigma/style.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
style = scigma.options.get("marker.style")
# set new value
scigma.options.set("marker.style", "qdot");
```
##### Related Settings:
[`color`](color), [`marker.size`](marker.size), [`point.size`](point.size), [`point.style`](point.style), [`style`](style)