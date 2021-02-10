<img align="right" src="images/ViewSettings.png">

The `cexpr` setting determines the [expression](viewing-transformations#axis-expressions-and-ranges) associated with the color map of the [coordinate system](ui-elements#the-coordinate-system). Most of the time, this will be the name of a variable or parameter of the [dynamical system](equation-systems), like `x` or `omega`. It is possible, however, to form more complex expressions involving any variable, parameter or user defined function, like `sqrt(x*x + y*y)`. Before rendering, the input data of any [[graph]] is transformed by evaluating the expression on the GPU. Note that `cexpr` only has a visible effect if the [`axes`](axes) setting is `xyc` or `xyzc`.
 
##### Default value: 
`<empty>`
##### Usage at the [console](ui-elements#the-console):
`c[expr]` _print current value_ <br>
`c[expr] <new expression> ` _set new value_

Here, `<new expression>` may be any valid GLSL 1.50 expression involving only previously defined variables, parameters and functions. Consult [[https://www.khronos.org/registry/OpenGL-Refpages/gl4/index.php]] for more information on available GLSL 1.50 functions. 

##### Usage at the [Python console](ui-elements#the-python-console):
The `cexpr` setting is introduced in [view.py](../tree/master/scigma/view.py), and can be accessed as follows:
```python
# get current value
cexpr = scigma.view.cexpr()
# set new value
scigma.view.cexpr("x*x");
```

##### Related Commands:
[`2d`](2d), [`3d`](3d), [`crange`](crange), [`xrange`](xrange), [`yrange`](yrange), [`zrange`](zrange)

##### Related Settings:
[`axes`](axes), [`xexpr`](xexpr), [`yexpr`](yexpr), [`zexpr`](zexpr)