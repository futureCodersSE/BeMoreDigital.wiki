# Adding a Graphical User Interface (GUI)

We are very used to interacting with apps through a GUI (using clicks, drop-downs, buttons, etc).  BUT Python is text-based and so doesn't have a GUI built in.  There is, however, a Python library that you can use to add a graphical user interface.

## Install the library PySimpleGUI

To do this, in the terminal window in Visual Studio Code, type:
```
python -m pip install --upgrade pysimplegui

```
Once it has finished installing, it will be ready to use.  In each Python file where you will use a GUI, add the line:

```
import PySimpleGUI as sg 

```
at the top (where you always use import).  NOW, every time you want to do something with a window, popup, or item in either you will use **sg** to indicate that you are using the PySimpleGUI library.  

HAVE A GO!  CREATE A FILE CALLED GUI.py

# Creating a window

1.  Create a window
In GUI.py, add the import statement above, then below it, add the following lines:

```
layout = []
window = sg.Window('title', layout, size=(500,500))

```
Run the program.