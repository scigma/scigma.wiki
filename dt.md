<img align="right" src="images/OdessaSettings.png">

The `dt` setting sets the time step for the external [ODESSA](https://dl.acm.org/doi/10.1145/42288.214371) integration algorithm.
 
##### Default value: 
`0.01`
##### Usage at the [console](ui-elements#the-console):
`dt` _print current value_ <br>
`dt 1e-3` _set new value (positive floating-point values only)_

##### Affects these commands:
[`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*) [`plot`](plot), [`plot*`](plot*) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `dt` setting is introduced in [iteration.py](../tree/master/scigma/iteration.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
dt = scigma.options.get("dt")
# set new value
scigma.options.set("dt", 1e-3);
```
##### Related Settings:
[`arc`](arc), [`ds`](ds)