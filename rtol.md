<img align="right" src="images/OdessaSettings.png">

The `rtol` setting is the absolute tolerance passed to the external [ODESSA](https://dl.acm.org/doi/10.1145/42288.214371) integration algorithm. The setting is documented in [odessa.f](../tree/master/source/external/odessa/odessa.f#L161).
 
##### Default value: 
`1e-9`
##### Usage at the [console](ui-elements#the-console):
`rtol` _print current value_ <br>
`rtol 1e-7` _set new value (positive floating-point values only)_

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `rtol` setting is introduced in [iteration.py](../tree/master/scigma/iteration.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
atol = scigma.options.get("rtol")
# set new value
scigma.options.set("rtol", 1e-7);
```
##### Related Settings:
[`atol`](atol), [`mxiter`](mxiter), [`type`](type)