SCIGMA supports two basic types of dynamical systems, namely [iterated maps](https://en.wikipedia.org/wiki/Iterated_function) and first-order [ODEs](https://en.wikipedia.org/wiki/Ordinary_differential_equation). The table below shows an example for each of those:

|[Hénon Map](https://en.wikipedia.org/wiki/H%C3%A9non_map)|[Forced Harmonic Oscillator](https://en.wikipedia.org/wiki/Harmonic_oscillator#Driven_harmonic_oscillators)|
|-|-|
|<img align="center" src="images/latex/henon.png" width=210>|<img align="center" src="images/latex/fharmosc.png" width=200>|

(note that for the Hénon map, which is a 2-dimensional system, the inverse equations, for stepping backwards, are also given). 

There are two ways to define dynamical systems: 
  * By using the [internal parser](equation-systems#internal-parser) (interactively at the [console](ui-elements#the-console) or by loading a [[SCIGMA script file]]. This is the preferred way if the equation systems are small and/or do not need a complete programming language (with arrays, loops, etc.) for their definition.
  * As a set of [Python functions](equation-systems#python-equations). If specifying the equations with the internal parser is not feasible. 

Regardless of the type of dynamical system and of the way equations are defined, SCIGMA distinguishes these types of user defined symbols:
  * **variables**: Dynamical variables, i.e. (_x_, _y_) and (_x_, _v_) in the two examples above.
  * **parameters**: Independent parameters, which may be changed by the user, but will not change their value during iteration/integration. (_a_, _b_) and (_A_, <img src="https://render.githubusercontent.com/render/math?math=\gamma">, _k_, _m_, <img src="https://render.githubusercontent.com/render/math?math=\Omega">) in the two examples above.
  * **(constant) functions**: Functions depending on variables or parameters, _F_ and <img src="https://render.githubusercontent.com/render/math?math=\omega"> in the forced harmonic oscillator example.
  * **step/time**: _t_ is a reserved symbol for the iteration step / current time that may be used for the definition of non-autonomous systems.

<img align="left" src="images/latex/omega.png" width=10>
<img align="left" src="images/latex/Omega.png" width=10>
<img align="left" src="images/latex/gamma.png" width=6>
<img src="https://render.githubusercontent.com/render/math?math=\omega">
<img src="https://render.githubusercontent.com/render/math?math=\Omega,\gamma">
<img src="https://render.githubusercontent.com/render/math?math=\gamma">


adfadklgjdsgadskf dkfdksjfdskfjdsalkfjdsalökfjdkls lsdfj lkösdafj lkdsöfj sdlköafj sadlköf jsdalkfj sdlköafj dslköfj sadlköfj dsalköfj asdlköfj adlsköf jasdlköfj dsalköf jsadlköfj lsdköf jdlskfj dsalköfj sdlköfjdslkfj dslköfj sdlköfjdslkfj sdlköf jsdlkfj sdlkf jsdlköfj sdlkfj sdlkfjsdlköfjsdlak fjsdlökfjsadälfjöasdjfsdflsdkakjf slkfj sdlkfj lksdfj lksdfj lsdkfj lksd jflskdj flksdfjlsdakfjlkdsfj lksdfj lksdfj lksdfjlksdfj lksdfj lsdkfj lsdkfj lksdjf lksdfj laöksjf lksdjf lksdjflksdjflksdj flksdf jlksaj flksdfj lksadfj lksdf jlksdfj lsdkf jlskafjlksadfjkldsfjldsk fjlksdajf lksdjflsdakfjlkdsöafj lsdkj lkdjf ldkfj lkdsf jioe oiwqeurowqijf owiejrü qjgüjf üfj fj efj iojq oj ijyvlyxnvylgsadö j j vijvoixycvi jeijewj ij i jfsdn lkdfj fjfi jdlskjfdsjf löskdfj lösfö sdalfadsölf jslkfj lsfjslödfj slökfsldfk jslf jlskf jslködfj sdlök fjslkfjs laf jlösaj fsölfj asöldkfj lsöaf jdslköf jslf jsdlöakf jlsaödkfj lsdköfj slfjsdlö fjsadölfjsadlöfjasdlöfj ölaföölsdj flsdökjf lkösfjlösjf lösdk fjlsöd fjlsödk fjlsödfj lsköfj löaj lksdj flöksdj flöksdf jlöskfjsdlökfj slöafjlösakdfj lsködf jslöfjslöfjsalöfjdslöfksdjfl kjslklsk jslaködfj löksdfj lsödkf jaslöf 

## Supported Types of Dynamical Systems
### Iterated Maps
### Ordinary Differential Equations (ODEs)
#### Stroboscopic maps
#### Poincare maps

## The Internal Equation Parser
### Variables

### Parameters

### Functions 

### Constant Functions

### Evaluation Operator

### Deletion Operator

## Python Equations

## Examples: 
### The Henon Map
#### Internal Parser
#### Python Script
### The Forced Harmonic Oscillator
#### Internal Parser
#### Python Script