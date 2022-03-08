Python is a simple and powerful programing language that is growing in popularity in the AEC industry.

All IDEA StatiCa packages are developed on the .NET platform. Using [Python.NET](http://pythonnet.github.io/) the libraries can be accessed and used by Python programmers.

# Installing Python (Desktop Environment)

Typical prerequisites for using Python on a desktop environment: 

* Install [Python v37](https://www.python.org/downloads/)
* Install [Python.NET](http://pythonnet.github.io/) as it is described on [here](https://github.com/pythonnet/pythonnet/wiki/Installation)

Visual Studio Code is a free lightweight code editor that is popular for python developments. Download and Install from [here](https://code.visualstudio.com/). 

## Referencing the IDEA Libraries

Typically required references when working with the IDEA Packages in Python: 

```python
# Typical Python References
import clr
import sys
import json
import math
import os
```
Referencing the IdeaStatiCa Plugin from the Installation Directory:

```python
idea_path = "C:\Program Files\IDEA StatiCa\StatiCa 21.1"
sys.path.append(idea_path);
clr.AddReference('IdeaStatiCa.Plugin')
clr.AddReference('IdeaRS.OpenModel')
```

from IdeaStatiCa.Plugin import ConnHiddenClientFactory
from IdeaRS.OpenModel import OpenModel as model




### Standard References

Libraries can be references using the common language runtime (CLR).

### Implementing Auto Complete of Modules in Python

//To Do


## Creating IOM with Python

//Todo

## IdeaStatiCa.PlugIn with Python

//Todo

## Examples
* 

## Case Studies
* [Using IDEA StatiCa plug-in with Jupyter Lab]() - To do

## Further Resources
* Steven Verner has created a Python project to simplify the use of the IDEA StatiCa Plugin API for optimization of Steel connections. Link to the [GitHub repository](https://github.com/stevenverwer/ideastaticapy) and instructions on installing.
* [Victor](https://www.viktor.ai/) provides a web-based application that allows integration with IDEA StatiCa online apps through a python based environment.