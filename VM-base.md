# Finding Executable Base Address

* vm.base(*partialPath*=None)

Returns the base address of the executable image (the main binary or a dynamic library) in memory whose mapped file path has a suffix *partialPath*. If *partialPath* is not provided or is *None*, then it will return the base address of the main executable.

For instance, if I have a game named Pong that has a library named 'Physics', both vm.base("/Applications/Pong.app/Contents/lib/Physics") and vm.base("/Physics") may return 0x8000 (making up this address). Using the latter call however is more flexible because it isn't completely dependent on where 'Physics' is located in the file system.

Note though that it is possible to run into a collision where executable images in the same process have similar names. For example, vm.base("Tool") will match both vm.base("/usr/bin/Tool") and vm.base("/usr/bin/MyTool") -- here, using "/Tool" may be sufficient to tell them apart.

Raises a *bitslicer.VirtualMemoryError* if the executable image could not be found.

Example:
```python
startMenuTitle = vm.readString8(vm.base() + 0x7E1C0)
```
