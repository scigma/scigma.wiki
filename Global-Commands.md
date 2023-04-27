This is an overview of all [commands](reference#commands-and-settings) that are associated with the general IO and program flow of SCIGMA. Many of them, especially the text output commands, are intended for use in [script](global-commands#running-command-scripts) files rather than in interactive sessions.

## Creating, Resetting and Destroying Graphics Windows
The [`new`](new) command will open a new, empty [graphics window](ui-elements#graphics-window-s), with default settings:
````
new
````
The new window duplicates all internal data structures and is therefore completely independent of the original window. Exchanging data between different graphics windows must be done at the [Python console](ui-elements-the-python-console)... [[example]]. Unfortunately, for now, there is a noticable drop in responsiveness when more than one window is opened.

The [`reset`](reset) command will delete all specified [dynamical equations](equation-systems) and delete all [[graphs]]. All settings will remain unchanged, though:
````
reset
````
If the equations should be kept and only all graphs should be deleted, the [`clear`](clear) command can be used instead.

The [`quit`](quit) command will destroy the graphics window:
````
quit
````
Much like the [`reset`](reset) command, this will erase all equations and data belonging to that particular window. The Python interpreter will still be running after the command has been issued. Entering another [`new`](new) command from the Python console will therefore create another window. 

## Running Command Scripts 
A sequence of [commands](reference#commands-and-settings) and [equation definitions](the-internal-equation-parser) may be combined into a text file, which may then be loaded into SCIGMA with the [`load`](load) command:
````
load script.dat
````
This will execute all commands in `script.dat` and then return control to the user. There are some commands that allow for rudimentary user interaction when running scripts. Namely, these are [`data`](data), [`dataln`](dataln), [`error`](error), [`errorln`](errorln), [`note`](note), [`warn`](warn), [`warnln`](warnln), which all write things to the console in different colors, and [`pause`](pause), which waits until the user presses ESC. Therefore, loading a script file with this content:
````
x' = -x
x = 1
note "plotting first trajectory"
plot 100
pause
x = -1
note "plotting second trajectory"
plot 100
````
Will prompt the user for pressing ESC between the first and second plotting commands. ... [[examples]]. 

## Running Python Scripts
Script files may also be prepared in Python, as almost every command (with the notable exception of [`pause`](pause)) has a corresponding Python command (see the [reference page](reference#commands-and-settings) of each command for the Python syntax). When the [`load`](load) command is called with a file that has the '.py' extension, SCIGMA expects the file to be valid Python source code, i.e. 
````
load script.py
````
will fail if `script.py` does not contain valid Python. Example of a valid script:   
```python
equations.parse("x' = -x")
equations.parse("x = 1")
note("plotting first trajectory")
iteration.plot(100)
equations.parse("x = -1")
note("plotting second trajectory")
iteration.plot(100)
```
Note that all functions provided by the `scigma` module are available in the execution context of the [`load`](load) command, so the `scigma` prefix is not needed. Entering or importing Python scripts at the Python console directly might need the prefix, depending on how you imported the `scigma` module (see [[Importing the Scigma module into python]]). Also, when you would like to specify a set of equations in Python directly, do not use the [`load`](load) command, but the [`equations`](equations) command.

## Dumping the Current Command History
When preparing script files, it might be helpful to experiment in an interactive SCIGMA session and, once you are content with the result, dump the commands to a text file. This is achieved with the [`history`](history) command. This example:
````
x' = -x
y' = y
x = 1
plot -100
history dump.txt 
````
will create the file `dump.txt` in the current working directory, containing the first four lines above (if these were the first commands of the session). The file may then be used as input for the [`load`](load) command. 

## Dumping the Current Session Output
Sometimes, you might not only be interested in the command history of a session, but also in the text output to the [`console`](ui-elements#the-console), which includes, e.g. positions and eigenvalues of [[fixed points]]. This is achieved with the [`session`](session) command:
````
x' = 1-x
guess
session dump.txt
````
This will create the file `dump.txt` in the current working directory, containing everything that was displayed on the console (including the entered commands and the output of the [`guess`](guess) command).  

