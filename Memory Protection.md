On OS X, memory is separated in regions. Each region is separated in pages. Applications on OS X typically use a page size of 4096 bytes.

Each page has a memory protection, which are three independent attributes that are either enabled or disabled: read, write, and execute.

Although not often necessary, Bit Slicer allows one to manually view and alter a page's memory protection.

1. Show Memory Viewer by navigating to *Memory -> Show Memory Viewer*
2. Optionally select what contents in memory viewer whose protection to change
3. Change or view the current protection by going to *Memory -> Change Memory Protection* - this will round to the nearest page