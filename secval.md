<img align="right" src="images/EquationsSettingsPoincare.png">

The `secval` setting is the value of the [dynamical variable](equation-systems#variables) defined in [`secvar`](secvar) which is used for the definition of the [Poincaré map](equation-systems#Poincaré-maps): Intersections with the plane [`secvar`](secvar) = [`secval`](secval) are detected.

##### Default value: 
`x`

##### Usage at the [console](ui-elements#the-console):
`secvar` _print current value_ <br>
`secval y` _set new value (only names of dynamical variables are allowed)_

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*) [`plot`](plot), [`plot*`](plot*) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `secvar` setting is implemented in [equations.py](../tree/master/scigma/equations.py) and can be accessed as follows:
```python
# get current value
secvar = scigma.equations.secvar()
# set new value
scigma.equations.secvar("y");
```
##### Related Settings:
[`maxtime`](maxtime), [`secdir`](secdir), [`secval`](secval)