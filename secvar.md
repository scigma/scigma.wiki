<img align="right" src="images/EquationsSettingsPoincare.png">

The `secvar` setting is the [dynamical variable](equation-systems#variables) in which intersections of a [Poincaré map](equation-systems#Poincaré-maps) with the plane [`secvar`](secvar) = [`secval`](secval) are detected (`+` for increasing values, `-` for decreasing values).

##### Default value: 
`+`

##### Usage at the [console](ui-elements#the-console):
`secdir` _print current value_ <br>
`secdir -` _set new value (`+` or `-` only)_

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*) [`plot`](plot), [`plot*`](plot*) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `secdir` setting is implemented in [equations.py](../tree/master/scigma/equations.py) and can be accessed as follows:
```python
# get current value
secdir = scigma.equations.secdir()
# set new value
scigma.equations.secdir("+");
```
##### Related Settings:
[`maxtime`](maxtime), [`secval`](secval), [`secvar`](secvar)