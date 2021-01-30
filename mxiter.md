<img align="right" src="images/OdessaSettings.png">

The `mxiter` setting sets the maximum number of internal steps to be taken by the external [ODESSA](https://dl.acm.org/doi/10.1145/42288.214371) integration algorithm. The setting is documented in [odessa.f](../tree/master/source/external/odessa/odessa.f#L901).
 
##### Default value: 
`10000`
##### Usage at the [console](ui-elements#the-console):
`mxiter` _print current value_ <br>
`mxiter 20000` _set new value (positive integer values only)_

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `mxiter` setting is introduced in [iteration.py](../tree/master/scigma/iteration.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
mxiter = scigma.options.get("mxiter")
# set new value
scigma.options.set("mxiter", 20000);
```
##### Related Settings:
[`atol`](atol), [`rtol`](rtol), [`type`](type)