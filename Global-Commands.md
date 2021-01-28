This is an overview of all [commands](reference#commands-and-settings) that are associated with the general IO and program flow of SCIGMA. Many of them, especially the text output commands, are intended for use in [script](global-commands#running-scigma-command-scripts) files rather than in interactive sessions.

## Creating, Resetting and Destroying SCIGMA Windows
The [`new`](new) command will open an new, empty SCIGMA window, with default settings. This window duplicates all internal data structures and is therefore completely independent of the original window. Exchanging data between different SCIGMA windows must be done at the [Python console](ui-elements-the-python-console)... [[example]]

The [`reset`](reset) command will delete all specified [dynamical equations](equation-systems) and delete all [[graphs]]. All settings will remain unchanged, though.

The [`quit`](quit) command will destroy the SCIGMA window, but keep the Python interpreter running and issuing another [`new`](new) command from the Python console will create another window.

## Dumping the Current Command History

## Dumping the Current Session Output

## Running SCIGMA Command Scripts 

## Running Python Scripts

