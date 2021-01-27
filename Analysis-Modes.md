_This is a subpage of [Equation Systems](equation-systems)._

Most of the [[algorithms]] implemented in SCIGMA take into account the [`mode`](setting) when interpreting the user-specified [dynamical equations](equation-systems) and behave differently depending on its value. Depending on the value of [`mode`](mode), more settings will become available (and necessary) to obtain meaningful results.

## Iterated Maps
This is selected by setting [`mode`](mode) to `map` :<img align="right" src="images/AnalysisModesMap.png">
````
mode map
````
Now, entering 
```
x' = x-1
x = 1
```
  

## Ordinary Differential Equations (ODEs)
This is selected by setting [`mode`](mode) to `ode` :<img align="right" src="images/AnalysisModesOde.png">
````
mode ode
````
### Stroboscopic Maps
This is selected by setting [`mode`](mode) to `strobe` :<img align="right" src="images/AnalysisModesStrobe.png">
````
mode strobe
````
### Poincaré Maps
This is selected by setting [`mode`](mode) to `Poincare` :<img align="right" src="images/AnalysisModesPoincare.png">
````
mode Poincare
````