#Code Injection

* debug.bytesBeforeInjection(*sourceAddress*, *destinationAddress*)

Returns a buffer of bytes from *sourceAddress* that will be overridden if you plan to later call *debug.injectCode* with both *sourceAddress* and *destinationAddress*. *sourceAddress* should be a memory address pointing to the instruction you'd like to create a hook to inject into, and *destinationAddress* should be pointing to where the you want the new code to be inserted.

Raises *bitslicer.DebuggerError* if the call fails. Currently far jumps in 64-bit processes between the *sourceAddress* and *destinationAddress* are not handled yet.

---

* debug.injectCode(*sourceAddress*, *destinationAddress*, *codeBuffer*)

Creates a hook that starts at *sourceAddress* and jumps to *destinationAddress*. At *destinationAddress*, a new *codeBuffer* is written to plus a jump back to the program's normal execution (an instruction following after *sourceAddress*). The instructions at *sourceAddress* are not preserved; if you want to preserve them, use *debug.bytesBeforeInjection*. If you want to insert them into the new code, concatenate the original buffer to your new code and pass it into *codeBuffer*. *destinationAddress* should most likely be retrieved by using *vm.allocate*. *codeBuffer* can be created by using *debug.assemble*.

Raises *bitslicer.DebuggerError* if unable to inject code or *BufferError* if buffer length is 0 or non-contiguous.

Example:

```python
#Inject Useless Code!
import bitslicer

ADDRESS_TO_HOOK_INTO = 0x41E3 #pointing to some instruction in memory

class Script(object):
    def __init__(self):
        self.originalBytes = debug.bytesBeforeInjection(ADDRESS_TO_HOOK_INTO)
        self.newMemory = vm.allocate()
        debug.injectCode(ADDRESS_TO_HOOK_INTO, self.newMemory, self.originalBytes + debug.assemble('nop'))
    def finish(self):
        debug.writeBytes(ADDRESS_TO_HOOK_INTO, self.originalBytes)
        vm.deallocate(self.newMemory)
```