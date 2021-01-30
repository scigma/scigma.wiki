<img align="right" src="images/StyleSettings.png">

The `style` setting determines how newly created [[graphs]] with multiple points are displayed on screen.
 
##### Default value: 
`points`
##### Usage at the [console](ui-elements#the-console):
`style` _print current value_ <br>
`style <new style> ` _set new value_

Here, `<new style>` must be one of
  * `points`
  * `lines`
  * `isolines`
  * `wireframe`
  * `solid`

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