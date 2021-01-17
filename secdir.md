<img align="right" src="images/EquationsSettingsPoincare.png">

The `secdir` setting is the direction in which intersections with the [`secvar`](secvar) = [`secval`](secval) plane are detected for [Poincaré maps](equation-systems#Poincaré-maps) (`+`/`-` for increasing/decreasing values of [`secvar`](secvar)).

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