##About
Breakpoints are used to halt execution of a program at certain point in order to inspect the program's current state and step through its execution.

##Configuring Breakpoints
In the Debugger Window, breakpoints are set with the "Break" checkboxes in the table. Once they are set, when a running program hits the breakpoint, the program will be paused.

##When a Breakpoints is hit, then what..?
When a breakpoint is hit, one can inspect the registers in the thread that was hit and inspect the backtrace to follow the program's execution.

There are several ways to step through the program once a breakpoint is hit:

1. **Continue execution** until another breakpoint is hit
2. **Step into next instruction**
3. **Step over *call* instructions**
4. **Step out of current function**

Buttons for these actions are located on the Debugger's toolbar. They also have shortcuts found in the Debug menu, as well as global hotkeys that can be configured in Preferences.
