## API Reference
Most of the methods below can throw a particular exception type on failure. When an uncaught error is thrown, your script will be terminated and the error will be logged.

Additionally, your script's *finish* method is not guaranteed to be called on error or if it's taking too long to finish (e.g, when performing some sort of intensive operation).

See below for a list of functions provided so far.

### Virtual Memory Functions

- [[Reading|VM read]]
- [[Writing|VM write]]
- [[Changing Protection|VM protection]]
- [[Pausing|VM pausing and unpausing]]
- [[Searching|VM scan bytes]]
- [[Executable Base|VM base]]
- [[Allocation/Deallocation|VM allocate and dealloacate]]
- [[Virtual Memory Properties|VM Properties]]

### Debug Functions

- [[Logging|Debug log]]
- [[Notifying|Debug notify]]
- [[Prompts & Activation|Debug prompt]]
- [[Fetching Symbols|Debug symbols]]
- [[Assembler/Disassembler|Debug disassembling and assembling]]
- [[Reading/Writing|Debug read and write]]
- [[Code Injection|Debug code injection]]
- [[Watching Accesses|Debug watching accesses]]
- [[Instruction Breakpoints|Debug instruction breakpoints]]
- [[Registering Hotkeys|Debug register hotkeys]]
- [[Accessing Labeled Variables|Accessing labeled variables]]