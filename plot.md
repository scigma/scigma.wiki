Iterates the current set of [[initial conditions]] (based on the currently selected [[graph]] or based on the [[cursor]] if no object is selected) and plots the resulting orbit or trajectory.

|where|is|my table at|
|-|-|-|
| signature | `p[lot] [n] [name]` |
| arguments | <ul><li>`n` is the number of iterations to plot (default is 1)</li><li>`name` is an identifier that will be assigned to the resulting [graph](Graphs) (default is `trXX`, where XX is a two-digit number that is increased for each new `plot` command)</li></ul> |
| output | None |
| affected by | |
| preconditions | an ODE or iterative map has been defined |
| postconditions | | 