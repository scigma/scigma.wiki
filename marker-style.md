<img align="right" src="images/MarkerStyleSettings.png">

The `marker.style` setting determines the point sprite that is used to display the current state in phase space if [`point.style`](point.style) is set to `none` for a computation. The same point sprite is also used for the current point during a [`replay`](replay), (with the value that was active when the original [[graph]] was created).  
 
##### Default value: 
`star`
##### Usage at the [console](ui-elements#the-console):
`marker.style` _print current value_ <br>
`marker.style <new marker.style>` _set new value_

Here, `marker.style` must be one of:
  * dot (<img align="bottom" src="images/dot.png">)
  * plus (<img src="images/plus.png">)
  * cross (<img src="images/cross.png">)
  * ring (<img src="images/ring.png">)
  * rdot (<img src="images/rdot.png">)
  * rplus (<img src="images/rplus.png">)
  * rcross (<img src="images/rcross.png">)
  * quad (<img src="images/quad.png">)
  * qdot (<img src="images/qdot.png">)
  * qplus (<img src="images/qplus.png">)
  * qcross (<img src="images/qcross.png">)
  * hash (<img src="images/hash.png">)
  * star (<img src="images/star.png">)
  * crosshair (<img src="images/crosshair.png">)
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