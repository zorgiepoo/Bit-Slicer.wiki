##Searching for Symbols

* debug.findSymbol(*symbolName*, *symbolOwner=None*)

Finds the first symbol matching *symbolName* and returns a corresponding memory address to it. If *symbolOwner* is provided, the search will be restricted to it. *symbolOwner* is an executable name like in the *vm.base* function.

Raises *bitslicer.DebuggerError* if the *symbolName* could not be found.

##Retrieving Symbols

* debug.symbolAt(*memoryAddress*)

Returns the debug symbol located at *memoryAddress*.

If no debug symbol is found, *None* is returned.