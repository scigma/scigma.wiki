<img align="right" src="images/EquationsSettingsPoincare.png">

The `secval` setting is the value of the [dynamical variable](equation-systems#variables) defined in [`secvar`](secvar), which is used for the definition of the [Poincaré map](equation-systems#Poincaré-maps): Intersections with the plane [`secvar`](secvar) = [`secval`](secval) are detected.

##### Default value: 
`0`

##### Usage at the [console](ui-elements#the-console):
`secval` _print current value_ <br>
`secval 0.25` _set new value (floating-point values)_

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*) [`plot`](plot), [`plot*`](plot*) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `secval` setting is implemented in [equations.py](../tree/master/scigma/equations.py) and can be accessed as follows:
```python
# get current value
secval = scigma.equations.secval()
# set new value
scigma.equations.secval(123.4);
```
##### Related Settings:
[`maxtime`](maxtime), [`secdir`](secdir), [`secvar`](secvar)