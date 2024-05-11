# Accessing Labeled Variables

*Note: Labeled variables are only available in version 1.8, which is currently in alpha and development.*

* debug.updateVariable(*label*, *address*)
* debug.variableAddress(*label*)

*debug.updateVariable* updates a variable in a search window that is identified by *label* with a new *address*. The *address* may be either a number or a string. If the *address* is a string, it can be an address expression used when editing variable addresses in the search window. This may include usages of evaluating pointers in `[]` or the use of `base()` or `label()`.

*debug.variableAddress* returns the address of a variable identified by *label* in the search window. This function raises a *bitslicer.DebuggerError* if no such *label* exists.

For more information on assigning custom labels to variables, check the section on [[labeled variables|Search-Windows#labeled-variables]].