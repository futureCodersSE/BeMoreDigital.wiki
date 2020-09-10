We are very used to interacting with apps through a GUI (using clicks, drop-downs, buttons, etc).  BUT Python is text-based and so doesn't have a GUI built in.  There is, however, a Python library that you can use to add a graphical user interface.

[Install graphical user interface](#Install-the-library-PySimpleGUI)  
[Creating a window](#Creating-a-window)  
[Changing the colour scheme](#Changing-the-colour-scheme)  

# Install the library PySimpleGUI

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
In GUI.py, add the import statement above, then add the following lines:

```
# define window layout
layout = [   
    [sg.Text('Hello World')]
]
# open the window, wait for things to happen and respond, then close
window = sg.Window('title', layout, size=(500,500))
event, values = window.read()
window.close()

```

_layout_ is where you will define what goes in the window  
_event_ will pick up things that happen in the window (clicks, typing, etc),
_values_ will eventually collect any data that is added in the window (in text boxes, drop downs, etc)  
 
**Run the program.**

Now experiment:  
1. change the window's title and size  
2. change the text that is shown  
3. change layout to add a second line of text as shown
```
layout = [   
    [sg.Text('Hello World')],
    [sg.Text('How are things?')]
]

```
4.  Add a third line of text  

# Changing the colour scheme

You can change the look of the window by choosing a colour theme.

Try this:
```
# set colour scheme
sg.theme('DarkTeal1')

# define window layout
layout = [   
    [sg.Text('Hello World')]
]

# open the window, wait for things to happen and respond, then close
window = sg.Window('title', layout, size=(500,500))
event, values = window.read()
window.close()

```
### Preview the themes so that you can choose
1.  Make a new file called themes.py
2.  Add the following code:
```
import PySimpleGUI as sg

sg.preview_all_look_and_feel_themes()

```
3. Run the code.  You will see all the available themes. Each has a name that you will use to set that theme.  Choose a theme.  
4. Now go back to your original file and change the theme to one of the available themes.  

[Home](https://github.com/futureCodersSE/BeMoreDigital/wiki)