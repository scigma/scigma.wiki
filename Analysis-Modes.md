_This is a subpage of [Equation Systems](equation-systems)._

Most of the [[algorithms]] implemented in SCIGMA take into account the [`mode`](setting) when interpreting the user-specified [dynamical equations](equation-systems) and behave differently depending on its value. Depending on the value of [`mode`](mode), more settings will become available (and necessary) to obtain meaningful results.

## Iterated Maps
<img align="right" src="images/AnalysisModesMap.png">

For this mode, switch the [`mode`](mode) setting to `map` :

````
mode map
````

This will treat the dynamical system as a discrete map. After entering
```
x' = x+1
x = 1
```


## Ordinary Differential Equations (ODEs)
<img align="right" src="images/AnalysisModesOde.png">
### Stroboscopic Maps
<img align="right" src="images/AnalysisModesStrobe.png">
### Poincaré Maps
<img align="right" src="images/AnalysisModesPoincare.png">