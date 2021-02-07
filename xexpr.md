<img align="right" src="images/ViewSettings.png">

The `xexpr` setting determines the [expression](viewing-transformations#axis-expressions-and-ranges) associated with the x-axis of the [`coordinate system`](ui-elements#the-coordinate-system). Most of the time, this will be the name of a variable or parameter of the [dynamical system](equation-systems), like `x` or `omega`. It is possible, however, to form more complex expressions involving any variable, parameter or user defined function, like `sqrt(x*x + y*y)`. Before rendering, the input data of any [[graph]] is transformed by evaluating the expression on the GPU. 
 
##### Default value: 
`x`
##### Usage at the [console](ui-elements#the-console):
`x[expr]` _print current value_ <br>
`x[expr] <new expression> ` _set new value_

Here, `<new expression>` may be any valid GLSL 1.50 expression involving only previously defined variables, parameters and functions. Consult [[https://www.khronos.org/registry/OpenGL-Refpages/gl4/index.php]] for more information on available GLSL 1.50 functions. 

##### Usage at the [Python console](ui-elements#the-python-console):
The `xexpr` setting is introduced in [view.py](../tree/master/scigma/view.py), and can be accessed as follows:
```python
# get current value
xexpr = scigma.view.xexpr()
# set new value
scigma.view.xexpr("x*x");
```

##### Related Settings:
[`cexpr`](cexpr), [`crange.max`](crange.max), [`crange.min`](crange.min), [`xrange.max`](xrange.max), [`xrange.min`](xrange.min), [`yexpr`](yexpr), [`yrange.max`](yrange.max), [`yrange.min`](yrange.min), [`zexpr`](zexpr), [`zrange.max`](zrange.max), [`zrange.min`](zrange.min),