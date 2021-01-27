_This is a subpage of [Equation Systems](equation-systems)._

Most of the [[algorithms]] implemented in SCIGMA take into account the [`mode`](setting) when interpreting the user-specified [dynamical equations](equation-systems) and behave differently depending on its value. Depending on the value of [`mode`](mode), more settings will become available (and necessary) to obtain meaningful results.

## Iterated Maps
This is selected by setting [`mode`](mode) to `map` :<img align="right" src="images/AnalysisModesMap.png">
````
mode map
````
[[Iterating]] the equation
```
x' = 1-x
```
with the [`plot`](plot) command will oscillate between `x` and `1-x` with each step. Looking for [[fixed points]] with the [`guess`](guess) command will find a neutrally stable fixed point at 0.5. The additional setting [`nperiod`](nperiod) is available, which allows investigating higher period solutions.

## Ordinary Differential Equations (ODEs)
This is selected by setting [`mode`](mode) to `ode` :<img align="right" src="images/AnalysisModesOde.png">
````
mode ode
````
[[Integrating]] the equation
```
x' = 1-x
```
with the [`plot`](plot) command will compute the time evolution of `x` for a number of time steps of length [`dt`](dt). Looking for [[fixed points]] with the [`guess`](guess) command will find a stable fixed point at 1.0. 

### Stroboscopic Maps
This is selected by setting [`mode`](mode) to `strobe` :<img align="right" src="images/AnalysisModesStrobe.png">
````
mode strobe
````
[[Iterating]] the equation
```
x' = sin(x)
```
with the [`plot`](plot) command will compute the time evolution of `x` for a number of time steps of length [`period`](period). This is setting is particularly interesting in conjunction with periodically forced systems. Looking for [[fixed points]] with [`guess`](guess) command will find an unstable fixed point at 0.0 and a stable fixed point at <img src="https://render.githubusercontent.com/render/math?math=\pi"> if [`period`](period) is set to <img src="https://render.githubusercontent.com/render/math?math=2\pi">. The additional setting [`nperiod`](nperiod) is available, which allows investigating higher period solutions.

### Poincaré Maps
This is selected by setting [`mode`](mode) to `Poincare` :<img align="right" src="images/AnalysisModesPoincare.png">
````
mode Poincare
````
[[Iterating]] the equations
```
x' = -y
y' = x
```
with the [`plot`](plot) command will compute a sequence of intersections of the circular trajectories with the y axis (from negative towards positive values of `x`). The dynamical variable, position and crossing direction of the Poincaré section depend on the [`secvar`](secvar), [`secval`](secval) and [`secdir`](secdir) settings, respectively. If no crossing is found after integrating for [`maxtime`](maxtime) since the last crossing, any algorithm operating in Poincaré mode terminates. The additional setting [`nperiod`](nperiod) is available, which allows investigating higher period solutions. 
