<img align="right" src="images/ModeSettings.png">

The `mode` setting determines whether the user-specified [dynamical system](equation-systems) will be treated as an [iterated map](analysis-modes#iterated-maps) or a system of ODEs. In the latter case, the equations may be analyzed as a set of [plain ODEs](analysis-modes#ordinary-differential-equations-odes), as a [stroboscopic map](analysis-modes#stroboscopic-maps) or as a [Poincaré map](analysis-modes#Poincaré-maps).

##### Default value: 
`ode`
##### Usage at the [console](ui-elements#the-console):
`mode` _print current value_ <br>
`mode <new mode>` _set new value (positive floating-point values only)_
Here, `<new mode> may take one of the values
  * `m[ap]`
  * `o[de]`
  * `s[trobe]`
  * `P[oincare]`

##### Affects these commands:
[`guess`](guess), [`guess*`](guess*), [`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*) [`plot`](plot), [`plot*`](plot*) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `mode` setting is implemented in [equations.py](../tree/master/scigma/equations.py) and can be accessed as follows:
```python
# get current value
mode = scigma.equations.mode()
# set new value
scigma.equations.mode("p");    # lower case abbreviation 'p' for Poincare is allowed
```
