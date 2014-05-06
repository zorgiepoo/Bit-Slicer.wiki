##API Reference
Most of the methods below can throw a particular exception type on failure. When an uncaught error is thrown, your script will be terminated and the error will be logged.

Additionally, your script's *finish* method is not guaranteed to be called on error or if it's taking too long to finish (e.g, when performing some sort of intensive operation).

Here's list of all the methods so far provided. Please note that since 1.7 is still in alpha, the behavior of these could change:

###Virtual Memory 

* vm.readInt8(*memoryAddress*)
* vm.readUInt8(*memoryAddress*)
* vm.readInt16(*memoryAddress*)
* vm.readUInt16(*memoryAddress*)
* vm.readInt32(*memoryAddress*)
* vm.readUInt32(*memoryAddress*)
* vm.readInt64(*memoryAddress*)
* vm.readUInt64(*memoryAddress*)
* vm.readPointer(*memoryAddress*)

Reads and returns an integer or pointer from memory at a particular *memoryAddress*. 'U' means Unsigned.

Raises *bitslicer.VirtualMemoryError* if unable to read the number of required bytes at *memoryAddress*.

---

* vm.writeInt8(*memoryAddress*, *value*)
* vm.writeUInt8(*memoryAddress*, *value*)
* vm.writeInt16(*memoryAddress*, *value*)
* vm.writeUInt16(*memoryAddress*, *value*)
* vm.writeInt32(*memoryAddress*, *value*)
* vm.writeUInt32(*memoryAddress*, *value*)
* vm.writeInt64(*memoryAddress*, *value*)
* vm.writeUInt64(*memoryAddress*, *value*)
* vm.writePointer(*memoryAddress*, *value*)

Writes an integer or pointer *value* at *memoryAddress*. 'U' means Unsigned.

Raises *bitslicer.VirtualMemoryError* if unable to write the number of required bytes at *memoryAddress*.

---

* vm.readFloat(*memoryAddress*)
* vm.readDouble(*memoryAddress*)

Reads and returns a float or double from *memoryAddress*. Be sure to use epsilons when making floating-point comparisons.

Raises *bitslicer.VirtualMemoryError* if unable to read the number of required bytes at *memoryAddress*.

---

* vm.writeFloat(*memoryAddress*, *value*)
* vm.writeDouble(*memoryAddress*, *value*)

Writes a float or double *value* to *memoryAddress*

Raises *bitslicer.VirtualMemoryError* if unable to write the number of required bytes at *memoryAddress*.

---

* vm.readString8(*memoryAddress*, *encoding='utf-8'*)
* vm.readString16(*memoryAddress*, *encoding='utf-16'*)

Reads a NULL terminated string (8 or 16 bit) at *memoryAddress*, decodes it using the specified *encoding*, and returns the string. The encoding argument is optional and defaults to utf-8 and utf-16 for vm.readString8 and vm.readString16 respectively.

Raises *bitslicer.VirtualMemoryError* if unable to read the number of required bytes at *memoryAddress* or convert the bytes into the specified *encoding*.

Example:
```
#!python
myString = vm.readString8(0x134FB424)
myString2 = vm.readString8(0x134FB444, 'ascii')
```

---

* vm.writeString8(*memoryAddress*, *buffer*)
* vm.writeString16(*memoryAddress*, *buffer*)

Writes the contents of *buffer* (which can be a string or bytes object) plus a 8 or 16 bit NULL terminating byte at *memoryAddress*.

Raises *bitslicer.VirtualMemoryError* if unable to write the number of required bytes at *memoryAddress* or raises a *BufferError* if unable to parse the *buffer*.

---

* vm.readBytes(*memoryAddress*, *numberOfBytes*)
* vm.writeBytes(*memoryAddress*, *buffer*)

*vm.readBytes* reads and returns a contiguous buffer from *memoryAddress* with size *numberOfBytes*.

*vm.writeBytes* writes a contiguous *buffer* into *memoryAddress*.

*vm.readBytes* raises *bitslicer.VirtualMemoryError* if unable to read *numberOfBytes* at *memoryAddress*. 

*vm.writeBytes* raises *bitslicer.VirtualMemoryError* if unable to write *buffer* at *memoryAddress* or raises a *BufferError* if unable to parse the *buffer*.

Note: If you are reading and writing instructions, use *debug.readBytes* and *debug.writeBytes* instead.

---

* vm.pause()
* vm.unpause()

Pauses and unpauses the current target process.

Internally, a reference count is used. So if you call *vm.pause()* twice consecutively, then you have to call *vm.unpause()* twice to resume the process.

Raises a *bitslicer.VirtualMemoryError* if pausing or unpausing fails for some unexpected reason.

---

* vm.scanByteString(*byteString*)
* vm.scanBytes(*bytesBuffer*)

Performs a virtual memory byte-array scan and returns a list of memory addresses where the byte-array has a match. Currently, these functions will only return up to the first 1,000 addresses that match. This may or may not later change. The difference between *vm.scanByteString* and *vm.scanBytes* is that the first takes in a byte string (eg: "01 0F 8A") which allows for wildcards (* or ?). The latter takes in a buffer.

Raises a *BufferError* if the *byteString* or *bytesBuffer* has a length of zero or is non-contiguous.

Example:
```
#!python
addresses = vm.scanByteString("0? 01 FA 32") #this may take a bit of time
debug.log(addresses[0]) #assuming len(addresses) > 0
```

---

* vm.base(*partialPath*=None)

Returns the base address of the executable image (the main binary or a dynamic library) in memory whose mapped file path has a suffix *partialPath*. If *partialPath* is not provided or is *None*, then it will return the base address of the main executable.

For instance, if I have a game named Pong that has a library named 'Physics', both vm.base("/Applications/Pong.app/Contents/lib/Physics") and vm.base("/Physics") may return 0x8000 (making up this address). Using the latter call however is more flexible because it isn't completely dependent on where 'Physics' is located in the file system.

Note though that it is possible to run into a collision where executable images in the same process have similar names. For example, vm.base("Tool") will match both vm.base("/usr/bin/Tool") and vm.base("/usr/bin/MyTool") -- here, using "/Tool" may be sufficient to tell them apart.

Raises a *bitslicer.VirtualMemoryError* if the executable image could not be found.

Example:
```
#!python
startMenuTitle = vm.readString8(vm.base() + 0x7E1C0)
```

---

* vm.allocate(*memoryAddress*, *numberOfBytes=4096*)
* vm.deallocate(*memoryAddress*)

Allocates and deallocates memory inside the process. *vm.allocate()* will return a memory address to newly allocated memory. The *numberOfBytes* parameter is optional and defaults to target's page size.

Raises *bitslicer.VirtualMemoryError* if memory could not be allocated or deallocated inside the process.

### Debugging

* debug.log(*object*)

Logs a string representation of *object* (using str(*object*)) to Bit Slicer's Logs window, which is shown by navigating to *Debug -> Show Logs* in the menubar. Errors encountered in scripts will be logged there as well.

* debug.notify(*title*, *message*)

Notifies the user by delivering a notification via OS X's Notification Center. This takes a *title* and an informative *message*, both which are strings.

Note that this method does nothing if the user is running OS X 10.7 where Notification Center doesn't exist.

Raises *BufferError* if the *message* or *title* could not be parsed correctly.

---

* debug.findSymbol(*symbolName*, *symbolOwner=None*)

Finds the first symbol matching *symbolName* and returns a corresponding memory address to it. If *symbolOwner* is provided, the search will be restricted to it. *symbolOwner* is an executable name like in the *vm.base* function.

Raises *bitslicer.DebuggerError* if the *symbolName* could not be found.

---

* debug.assemble(*string*, *instructionPointer=0x0*)
* debug.disassemble(*buffer*, *instructionPointer=0x0*)

Assembles and disassembles code using yasm and udis86, respectively (the same tools Bit Slicer uses).

*debug.assemble* takes a *string* with instructions delimited by newline characters and returns a buffer resulting in the machine code.

*debug.disassemble* does the reverse: it takes a *buffer* and returns the instructions in text as a string.

The *instructionPointer* is used for calculating relative branch addresses; it's optional and defaults to 0x0.

*debug.assemble* raises a *ValueError* if unable to assemble the passed *string*.

*debug.disassemble* raises a *BufferError* if the passed *buffer* is zero length or non-contiguous.

---

* debug.readBytes(*memoryAddress*, *size*)
* debug.writeBytes(*memoryAddress*, *buffer*)

Like *vm.readBytes* and *vm.writeBytes*, except only used for reading and writing instructions. This is because Bit Slicer's instruction breakpoints work by modifying them; these functions will read and write the bytes ignoring the modifications used for breakpoints.

*debug.readBytes* raises a *bitslicer.VirtualMemoryError* if unable to read *size* bytes at *memoryAddress*.

*debug.writeBytes* raises a *bitslicer.VirtualMemoryError* if unable to write *buffer* at *memoryAddress* or raises a *BufferError* if the *buffer* is zero length or non-contiguous.

---

* debug.bytesBeforeInjection(*sourceAddress*, *destinationAddress*)

Returns a buffer of bytes from *sourceAddress* that will be overridden if you plan to later call *debug.injectCode* with both *sourceAddress* and *destinationAddress*. *sourceAddress* should be a memory address pointing to the instruction you'd like to create a hook to inject into, and *destinationAddress* should be pointing to where the you want the new code to be inserted.

Raises *bitslicer.DebuggerError* if the call fails. Currently far jumps in 64-bit processes between the *sourceAddress* and *destinationAddress* are not handled yet.

---

* debug.injectCode(*sourceAddress*, *destinationAddress*, *codeBuffer*)

Creates a hook that starts at *sourceAddress* and jumps to *destinationAddress*. At *destinationAddress*, a new *codeBuffer* is written to plus a jump back to the program's normal execution (an instruction following after *sourceAddress*). The instructions at *sourceAddress* are not preserved; if you want to preserve them, use *debug.bytesBeforeInjection*. If you want to insert them into the new code, concatenate the original buffer to your new code and pass it into *codeBuffer*. *destinationAddress* should most likely be retrieved by using *vm.allocate*. *codeBuffer* can be created by using *debug.assemble*.

Raises *bitslicer.DebuggerError* if unable to inject code or *BufferError* if buffer length is 0 or non-contiguous.

Example:

```
#!python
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

---

* debug.watchWriteAccesses(*memoryAddress*, *numberOfBytes*, *callback*)
* debug.watchReadAndWriteAccesses(*memoryAddress*, *numberOfBytes*, *callback*)
* debug.removeWatchAccesses(*memoryAddress*)
* def callback(self, dataAddress, instructionAddress, registers)

*debug.watchWriteAccesses* and *debug.watchReadAndWriteAccesses* set up a hardware watchpoint to watch for when a value at *memoryAddress* with length *numberOfBytes* is written into, or read & written into, respectively. *numberOfBytes* must be either 1, 2, 4, or 8 if the target is a 64-bit process. Additionally, *memoryAddress* should be byte-aligned according to *numberOfBytes*.

You will need to pass a *callback* which takes an address to memory address being accessed, an address to instruction that accessed it, and a dictionary of available registers. See example below.

Note that today's hardware can only support up to 4 hardware breakpoints, so it's not too unlikely that these can fail.

Finally, you can remove watching for accesses by passing the *memoryAddress* you want to stop observing into a *debug.removeWatchAccesses* call. Note that all watchpoints are removed when a script terminates regardless whether or not you explicitly remove them.

*debug.watchWriteAccesses* and *debug.watchReadAndWriteAccesses* raise *bitslicer.DebuggerError* if a watchpoint could not be added or a *ValueError* if the *callback* is not callable.

Example:
```
#!python
#Watch Data!
from bitslicer import *

LIVES_ADDRESS = 0x1A164

class Script(object):
    def __init__(self):
        self.oldLives = vm.readInt32(LIVES_ADDRESS)
        debug.watchWriteAccesses(LIVES_ADDRESS, 4, self.livesChanged)
        
    def livesChanged(self, dataAddress, instructionAddress, registers):
        newLives = vm.readInt32(dataAddress)
        #look up python formatters if you're unfamilar with them
        debug.log("Hey, I saw you change! You used to be %d, now you are %d" % (self.oldLives, newLives))
        debug.log("Instruction %s accessed data at address %s" % (hex(instructionAddress), hex(dataAddress)))
        debug.log(registers)

        #stop watching since I'm only interested in the first change
        debug.removeWatchAccesses(dataAddress)
```

---

* debug.addBreakpoint(*memoryAddress*, *callback*)
* debug.removeBreakpoint(*memoryAddress*)
* debug.resume()
* debug.writeRegisters(*registers*)
* def callback(self, instructionPointer, registers)

*debug.addBreakpoint* sets up an instruction breakpoint at *memoryAddress* and will call your *callback* when hit. The *callback* takes an instruction pointer, and a table of registers as arguments.

After your *callback* is invoked, you should make a *debug.resume()* call (or one of the stepping functions described further down) which will continue your target's execution. This is typically done at the end of your *callback*, but can be done later. When your script terminates, the target will be resumed even if you don't explicitly call *debug.resume()* yourself.

In your *callback*, you can also use *debug.writeRegisters* to alter the halted thread's registers, which takes a dictionary of register names and values. If the size you're writing to a value is ambiguous, you may have to provide the value as a bytearray or buffer object. *debug.writeRegisters* cannot be called if the target is resumed.

To remove your breakpoint, call *debug.removeBreakpoint* and pass in the *memoryAddress* to remove. Note that all breakpoints will automatically be removed when a script is disabled, so there's no need to remove them in your finish method.

*debug.addBreakpoint* raises *bitslicer.DebuggerError* if a breakpoint could not be added to the instruction located at *memoryAddress*, or raises *ValueError* if *callback* is not callable.

*debug.removeBreakpoint* raises *bitslicer.DebuggerError* if the instruction located at *memoryAddress* could not be parsed.

*debug.writeRegisters* raises *bitslicer.DebuggerError* if it fails to write the new registers or raises *ValueError* if one of the values in the *registers* dictionary could not be handled.

Example:
```
#!python
#Instruction Breakpoints!
import bitslicer
import struct

ADD_HEALTH_ADDRESS = 0x10D486A05

class Script(object):
    def __init__(self):
        debug.addBreakpoint(ADD_HEALTH_ADDRESS, self.addHealth)
        
    def addHealth(self, instructionAddress, registers):
        oldValue = vm.readInt8(registers['rax'] + registers['rsi'] + 0x4)
        debug.log(oldValue)
        
        debug.writeRegisters({'rax' : 0x1000, 'xmm0' : struct.pack('<f', 1.0)})
        
        #only interested in first time called
        debug.removeBreakpoint(instructionAddress)
        debug.resume()

```
---
* debug.stepIn(*callback*)
* debug.stepOver(*callback*)
* debug.stepOut(*callback*)
* def callback(self, instructionPointer, registers)

Alternatively instead of calling *debug.resume()* from a breakpoint callback, one of these functions can be used. These functions will resume from the breakpoint and will break and invoke the specified *callback* after execution has been stepped.

The differences between the three stepping functions are:

*debug.stepIn* steps a single instruction before breaking

*debug.stepOver* steps over a function call or a single instruction otherwise before breaking

*debug.stepOut* steps until after returning out of the current function before breaking

Raises *ValueError* if *callback* is not callable or *bitslicer.DebuggerError* in the case of *debug.stepOver* and *debug.stepOut* if unable to find the instructions to step toward.

---

* debug.backtrace()

Returns a list of instruction memory addresses showing the program's backtrace. This is similar to the backtrace in the Debugger window. Note that this can only be called when a breakpoint you set up is hit, and will only apply for the thread that caused the breakpoint to be hit.

Raises *bitslicer.DebuggerError* if unable to retrieve a backtrace or if not at a halted breakpoint state.