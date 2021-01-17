<img align="right" src="images/EquationsSettingsPoincare.png">

The `maxtime` setting is the longest expected time interval between two successive intersections of a [Poincaré map](equation-systems#Poincaré-maps). If this time is exceeded during any command that iterates the Poincaré map (e.g. [`plot`](plot) or [`guess`](guess)), the command will stop with an error.

##### Default value: 
`100.0`
##### Usage at the [console](ui-elements#the-console):
`maxtime`     _print current value_ <br>
`maxtime 50.` _set new value (positive floating-point values only)_

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*) [`plot`](plot), [`plot*`](plot*) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `maxtime` setting is implemented in [equations.py](../tree/master/scigma/equations.py) and can be accessed as follows:
```python
# get current value
maxtime = scigma.equations.maxtime()
# set new value
scigma.equations.maxtime(123);
```
##### Related Settings:
[`secdir`](secdir), [`secval`](secval), [`secvar`](secvar)



