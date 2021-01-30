<img align="right" src="images/OdessaSettings.png">

The `type` setting informs the external [ODESSA](https://dl.acm.org/doi/10.1145/42288.214371) integration algorithm whether the equation system is stiff or non-stiff. The setting is documented in [odessa.f](../tree/master/source/external/odessa/odessa.f#L108).
 
##### Default value: 
`stiff`
##### Usage at the [console](ui-elements#the-console):
`type` _print current value_ <br>
`type <new type>` _set new value_

Here, `<new type>` must be one of
  * `stiff`
  * `non-stiff`

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*), [`plot`](plot), [`plot*`](plot*), [`sweep`](sweep) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `type` setting is introduced in [iteration.py](../tree/master/scigma/iteration.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
type = scigma.options.get("type")
# set new value
scigma.options.set("type", "non-stiff");
```
##### Related Settings:
[`atol`](atol), [`mxiter`](mxiter), [`rtol`](rtol)