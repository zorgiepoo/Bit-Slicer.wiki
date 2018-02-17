# Hotkeys

To use the functions below, you will probably want to import these modules at the top of your script:

```python
import keycode
import keymod
```
which have these following constants:
```python
#key codes based on position
keycode.A
keycode.S
keycode.D
keycode.F
keycode.H
keycode.G
keycode.Z
keycode.X
keycode.C
keycode.V
keycode.B
keycode.Q
keycode.W
keycode.E
keycode.R
keycode.Y
keycode.T
keycode.O
keycode.U
keycode.I
keycode.P
keycode.L
keycode.J
keycode.K
keycode.N
keycode.M
keycode.NUM1
keycode.NUM2
keycode.NUM3
keycode.NUM4
keycode.NUM6
keycode.NUM5
keycode.EQUAL
keycode.NUM9
keycode.NUM7
keycode.MINUS
keycode.NUM8
keycode.NUM0
keycode.RIGHT_BRACKET
keycode.LEFT_BRACKET
keycode.QUOTE
keycode.SEMICOLON
keycode.BACKSLASH
keycode.COMMA
keycode.SLASH
keycode.PERIOD
keycode.GRAVE
keycode.KEYPAD_DECIMAL
keycode.KEYPAD_MULTIPLY
keycode.KEYPAD_PLUS
keycode.KEYPAD_CLEAR
keycode.KEYPAD_DIVIDE
keycode.KETPAD_ENTER
keycode.KEYPAD_MINUS
keycode.KEYPAD_EQUALS
keycode.KEYPAD0
keycode.KEYPAD1
keycode.KEYPAD2
keycode.KEYPAD3
keycode.KEYPAD4
keycode.KEYPAD5
keycode.KEYPAD6
keycode.KEYPAD7
keycode.KEYPAD8
keycode.KEYPAD9

#special key codes
keycode.RETURN
keycode.TAB
keycode.SPACE
keycode.DELETE
keycode.ESCAPE
keycode.COMMAND
keycode.SHIFT
keycode.CAPS_LOCK
keycode.OPTION
keycode.CONTROL
keycode.RIGHT_SHIFT
keycode.RIGHT_OPTION
keycode.RIGHT_CONTROL
keycode.FUNCTION
keycode.VOLUME_UP
keycode.VOLUME_DOWN
keycode.MUTE
keycode.F1
keycode.F2
keycode.F3
keycode.F4
keycode.F5
keycode.F6
keycode.F7
keycode.F8
keycode.F9
keycode.F10
keycode.F11
keycode.F12
keycode.F13
keycode.F14
keycode.F15
keycode.F16
keycode.F17
keycode.F18
keycode.F19
keycode.F20
keycode.HELP
keycode.HOME
keycode.PAGE_UP
keycode.PAGE_DOWN
keycode.FORWARD_DELETE
keycode.END
keycode.LEFT_ARROW
keycode.RIGHT_ARROW
keycode.DOWN_ARROW
keycode.UP_ARROW

#key modifiers
keymod.NONE
keymod.SHIFT
keymod.COMMAND
keymod.ALPHA_LOCK
keymod.OPTION
keymod.CONTROL
keymod.FUNCTION
```

## Registering

* debug.registerHotkey(*keycode*, *keymodflags*, *callback*)
* def callback(hotkeyID):

*debug.registerHotkey* registers a global hotkey that has key code *keycode* and modifier flags *keymodflags*, and returns an ID associated with the hotkey.

When the hotkey is invoked by the user, the *callback* is triggered with the ID of the hotkey that was invoked.

All hotkeys are automatically unregistered upon script termination.

Raises *ValueError* if the callback is not callable and *bitslicer.DebuggerError* if the hotkey failed to register. This could be because the global hotkey is already in use by the user or the system.

### Example:
```python
#Hotkeys Example
import bitslicer
import keycode, keymod

class Script(object):
    def __init__(self):
        debug.registerHotkey(keycode.F1, keymod.FUNCTION | keymod.COMMAND, self.logHello)
        debug.registerHotkey(keycode.SPACE, keymod.NONE, self.logWhat)

    def logHello(self, hotkeyID):
        debug.log("Hello there!")

    def logWhat(self, hotkeyID):
        debug.log("What")
```

## Unregistering

* debug.unregisterHotkey(*hotkeyID*)

Unregisters the hot key associated with *hotkeyID* which can be obtained from the return value of *debug.registerHotkey*.

All hotkeys are automatically unregistered upon script termination, so it is not necessary to call this before the script finishes.

Raises a *bitslicer.DebuggerError* if the hotkey failed to unregister or if it was never registered.

## Detecting Registration

* debug.isRegisteredHotkey(*keycode*, *keymodflags*)

Returns a boolean whether or not a global hotkey is registered with *keycode* and *keymodflags*. This checks hotkeys the user registered in Bit Slicer's Preferences as well as global hotkeys in use by the system.