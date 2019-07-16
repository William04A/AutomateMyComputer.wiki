# Native actions
Below, you will find a list of AutomateMyComputer 2.0´s native actions and how to use them in your script.

### Startprogram
A very simple action that uses Python´s os.startfile() to start a file on your computer, equal to what happens when you double-click it.

This action has one required parameter which is "path" that represents the file path to the program that you want to open. Example action code:

`,"action": {"name": "startprogram", "path": "PATH TO FILE HERE"}`

### Keyboard
An action for typing text on your keyboard. Based on pyautogui´s typewrite() function.

**Requires:** PyAutoGUI

This action has one required parameter which is "text" that represents the text that you want to type on your keyboard. 

There is also the optional parameter "interval" to control how long time you want it to take for your message to be written. The interval parameter should be in seconds.

Example action code (with interval parameter set):

 `,"action": {"name": "keyboard", "text": "TEXT TO TYPE", "interval": 0}`

Example action code (without interval parameter set):

 `,"action": {"name": "keyboard", "text": "TEXT TO TYPE"}`

### More actions being added soon.
