<img align="right" src="images/PointStyleSettings.png">

The `point.style` setting determines the point sprite that is used to display newly created [[graphs]] with multiple points (with the exception of [[continuation branches]] - for these, the point style is handled by the [`cont`](cont) command). This setting only takes effect if [`style`](style) is set to `points`. 
 
##### Default value: 
`dot`
##### Usage at the [console](ui-elements#the-console):
`point.style` _print current value_ <br>
`point.style plus ` _set new value (positive floating-point values only)_

Usually, `dot` is the most suitable setting. This draws a filled circle with a diameter of [`point.size`](point.size) pixels for each point. See [`marker.style`](marker-style) for a description of the other options. When set to `none`, only the last computed point of a graph is drawn with a [[special, bigger symbol]].

##### Affects these commands:
[`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `point.style` setting is introduced in [style.py](../tree/master/scigma/style.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
style = scigma.options.get("point.style")
# set new value
scigma.options.set("point.style", "qdot");
```
##### Related Settings:
[`color`](color), [`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`style`](style)