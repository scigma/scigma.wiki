The `maxtime` setting is the longest expected time interval between two successive intersections of a [Poincaré map](equation-systems#Poincaré-maps). If this time is exceeded during any command that iterates the Poincaré map (e.g. [`plot`](plot) or [`guess`](guess)), the command will stop with an error.

##### Default value: 
`100.0`

##### Usage at the [console](ui-elements#the-console):
`maxtime 50.` _sets the value (positive floating-point value only)<br>
`maxtime`     _prints the current value
````

##### Usage at the [Python console](ui-elements#the-python-console):