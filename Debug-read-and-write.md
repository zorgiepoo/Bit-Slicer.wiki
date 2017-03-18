# Read/Write Instruction Bytes

* debug.readBytes(*memoryAddress*, *size*)
* debug.writeBytes(*memoryAddress*, *buffer*)

Like *vm.readBytes* and *vm.writeBytes*, except only used for reading and writing instructions. This is because Bit Slicer's instruction breakpoints work by modifying them; these functions will read and write the bytes ignoring the modifications used for breakpoints. *debug.writeBytes* will also automatically change the memory protection residing at *memoryAddress* and revert it after if necessary.

*debug.readBytes* raises a *bitslicer.VirtualMemoryError* if unable to read *size* bytes at *memoryAddress*.

*debug.writeBytes* raises a *bitslicer.VirtualMemoryError* if unable to write *buffer* at *memoryAddress* or raises a *BufferError* if the *buffer* is zero length or non-contiguous.
