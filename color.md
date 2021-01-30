<img align="right" src="images/ColorSettings.png">

The `color` setting determines the color in which newly created [[graphs]] are displayed on screen. This setting is not applied if a [[color scheme]] is active (i.e. if [`axes`](axes) is set to `xyc` or `xyzc`).
 
##### Default value: 
`red` _(r 208, g 0, b 0, a 255)_
##### Usage at the [console](ui-elements#the-console):
`color` _print current value_ <br>
`color <new color> ` _set new value_

Here, `<new color>` may be specified as
  * a keyword: SCIGMA has a number of more or less aptly named preset colors defined in [color.py](../tree/master/scigma/color.py), e.g.
    ````
    color pink
    ````
  * a zero based index into the list of color keywords, e.g.
    ````
    color 4
    ````
  * a list of 3 (4) floating-point values between 0.0 and 1.0, denoting red, green, blue (and alpha) values:
    ````
    color 1 0 0.5 1
    ````

##### Affects these commands:
[`cont`](cont), [`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `color` setting is introduced in [style.py](../tree/master/scigma/style.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
color = scigma.options.get("color")    # returns [r, g, b, a] each in [0.0 - 1.0]
# set new value (to green in this example)
scigma.options.set("color", [0, 1, 0]);
scigma.options.set("color", [0, 1, 0, 1]);
scigma.options.set("color", "green");
scigma.options.set("color", 1);
```
##### Related Settings:
[`marker.size`](marker.size), [`marker.style`](marker.style), [`point.size`](point.size), [`point.style`](point.style), [`style`](style)