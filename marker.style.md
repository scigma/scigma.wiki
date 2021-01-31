<img align="right" src="images/MarkerStyleSettings.png">

The `marker.style` setting determines the point sprite that is used to display the current state in phase space if [`point.style`](point.style) is set to `none` for a computation. The same point sprite is also used for the current point during a [`replay`](replay), (with the value that was active when the original [[graph]] was created).  
 
##### Default value: 
`star`
##### Usage at the [console](ui-elements#the-console):
`marker.style` _print current value_ <br>
`marker.style <new marker.style>` _set new value_

Here, `marker.style` must be one of:<br>
<img align="bottom" src="images/dot.png"> `dot` <br>
<img src="images/plus.png"> `plus`, also used to mark [[saddle node bifurcations]] <br>
<img src="images/cross.png"> `cross`, also used to mark [[Hopf bifurcations]] <br>
<img src="images/ring.png"> `ring`, also used to mark [[unstable fixed points of ODEs]] <br>
<img src="images/rdot.png"> `rdot`, also used to mark [[stable fixed points of ODEs]] <br>
<img src="images/rplus.png"> `rplus` <br>
<img src="images/rcross.png"> `rcross` <br>
<img src="images/quad.png"> `quad`, also used to mark [[unstable fixed points of maps]] <br>
<img src="images/qdot.png"> `qdot`, also used to mark [[stable fixed points of maps]] <br>
<img src="images/qplus.png"> `qplus` <br>
<img src="images/qcross.png"> `qcross` <br>
<img src="images/hash.png"> `hash` <br>
<img src="images/star.png"> `star` <br>
<img src="images/crosshair.png"> `crosshair`, also used to display the [cursor](ui-elements#the-cursor) <br>
`none`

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