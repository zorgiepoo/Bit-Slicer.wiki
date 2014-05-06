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

##Conditional Breakpoints

Sometimes you may only want to break at a breakpoint if some condition is met, especially for an instruction that may be executed frequently for various different reasons.

Here are examples of valid expressions:

* eax > 4 and eax < 10
* rbp == 0x140508F
* vm.readInt8(eax + esi + 0x432) == 1

These expressions are evaluated with Python, and you have access to the methods belonging to the *vm object* as documented in the [[Scripting Functions]] reference. You also have access to the registers that would be displayed in the debugger when a breakpoint hits.