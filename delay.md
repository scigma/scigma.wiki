<img align="right" src="images/DrawingSettings.png">

The `delay` setting is the artificial plotting delay in seconds. If this value is not zero, SCIGMA waits for this time before plotting the next step of an [integration/iteration](iteration-and-integration). In combination with the [`replay`])(replay) command, this feature can be used to better observe the temporal evolution of a state in phase space over time. If one step takes more than `delay` time to compute, SCIGMA will plot the trajectory/orbit as far as there is data available in real time, which is also the behavior for zero delay. 
 
##### Default value: 
`0.0`
##### Usage at the [console](ui-elements#the-console):
`delay` _print current value_ <br>
`delay 0.1` _set new value (positive floating-point values only)_

##### Affects these commands:
[`mstable`](mstable), [`mstable*`](mstable*), [`munstable`](munstable), [`munstable*`](munstable*) [`plot`](plot), [`plot*`](plot*), [`replay`](replay) 

##### Usage at the [Python console](ui-elements#the-python-console):
The `delay` setting is introduced in [style.py](../tree/master/scigma/style.py), but it is accessed via the generic get/set mechanism in [options.py](../tree/master/scigma/options.py)
```python
# get current value
delay = scigma.options.get("delay")
# set new value
scigma.options.set("delay", 1.0);
```
