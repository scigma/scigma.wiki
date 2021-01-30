<img align="right" src="images/ColorSettings.png">

The `color` setting determines the color in which newly created [[graphs]] with multiple points are displayed on screen. This setting is not applied if a [[color scheme]] is active (i.e. if [`axes`](axes) is set to `xyc` or `xyzc`).
 
##### Default value: 
`red` _(RGB 208, 0, 0, Alpha 255)_
##### Usage at the [console](ui-elements#the-console):
`color` _print current value_ <br>
`color <new color> ` _set new value_

Here, `<new color>` may be specified
  * `points`: Graphs are displayed as sequence of disconnected points (with [`point.size`](point.size) and [`point.style`](point.style))
  * `lines`: Graphs are displayed as sequence of continuous line segments.
  * `isolines`: When a calculation is started from [[multiple initial conditions]], this option connects all points of the same iteration step with line segments (instead of connecting all points reached from the same initial condition).
  * `wireframe`: Only available for [[2D-surfaces]] ([`sweep`](sweep)), will display the surface as a wireframe model.
  * `solid`: Only available for [[2D-surfaces]] ([`sweep`](sweep)), will display the surface as a Phong shaded solid model.
  * _~~`polygon`~~: intended for future extensions, currently unavailable_ 

##### Affects these commands:
[`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `style` setting is introduced in [style.py](../tree/master/scigma/style.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
style = scigma.options.get("style")
# set new value
scigma.options.set("style", "isolines");
```
##### Related Settings:
[`color`](color), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style)