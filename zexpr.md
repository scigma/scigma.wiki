<img align="right" src="images/ViewSettings.png">

The `zexpr` setting determines the [expression](viewing-transformations#axis-expressions-and-ranges) associated with the z-axis of the [`coordinate system`](ui-elements#the-coordinate-system). Most of the time, this will be the name of a variable or parameter of the [dynamical system](equation-systems), like `z` or `omega`. It is possible, however, to form more complex expressions involving any variable, parameter or user defined function, like `sqrt(x*x + y*y)`. Before rendering, the input data of any [[graph]] is transformed by evaluating the expression on the GPU. 
 
##### Default value: 
`<empty>`
##### Usage at the [console](ui-elements#the-console):
`z[expr]` _print current value_ <br>
`z[expr] <new expression> ` _set new value_

Here, `<new expression>` may be any valid GLSL 1.50 expression involving only previously defined variables, parameters and functions. Consult [[https://www.khronos.org/registry/OpenGL-Refpages/gl4/index.php]] for more information on available GLSL 1.50 functions. 

##### Usage at the [Python console](ui-elements#the-python-console):
The `zexpr` setting is introduced in [view.py](../tree/master/scigma/view.py), and can be accessed as follows:
```python
# get current value
zexpr = scigma.view.zexpr()
# set new value
scigma.view.zexpr("z*z");
```

##### Related Settings:
[`cexpr`](cexpr), [`crange.max`](crange.max), [`crange.min`](crange.min), [`xexpr`](xexpr), [`xrange.max`](xrange.max), [`xrange.min`](xrange.min), [`yexpr`](yexpr), [`yrange.max`](yrange.max), [`yrange.min`](yrange.min), [`zrange.max`](zrange.max), [`zrange.min`](zrange.min)