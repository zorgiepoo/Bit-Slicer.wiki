## Definition
A pointer is a memory address. A pointer variable is a variable whose value is a pointer; this memory address is pointing to some data in memory.

## For Instance
Say a player found their health variable in a game. After the player dies, they notice that their health variable is no longer valid. There might be a pointer variable though that always holds the correct address of the player's health.

## Testing it out
I wrote a small test program, [FindPointerTest](https://zgcoder.net/software/bitslicer/dist/other/FindPointerTest.zip), to help understand the concept. Download the program and run it.

1. Search and find the counter variable in Bit Slicer. Use the increase counter button to change its value.
2. If more than one result is returned, find which variable is the actual legit one and not a dummy. This can be done by changing its value in Bit Slicer and hitting Increase Counter button to update the display. Remove all dummy results.
3. Search for a pointer to the variable by going to *Variable -> Search Pointer to Variable*. A pointer variable should be added to the table whose value points to the counter variable's address.
4. In the test program, hit the 'Change pointer' button. Notice that the pointer variable's value changes, however, the original counter variable you've found is no longer valid (try hitting increase counter button to see for yourself)
5. We can fix this by modifying the counter's variable's address in dynamic way. Copy the address from the pointer variable by going to *Edit -> Copy Address*, then edit the address for the counter variable we're going to fix, and paste in the address and enclose it with square brackets. It should look something similar to `[0x112F28B80]`. This will tell Bit Slicer to read the pointer at the address enclosed by `[]`'s for the variable's address.
6. If all goes well the value should be the counter value. When hitting 'Change pointer', the counter variable still remains valid.

## Conclusion
This is a basic example. Often, there might be data that doesn't have pointers pointing to it directly, but by some kind of offset. For example, if `0x112F29C90` is a pointer to a player's x location, and I had to get the player's x location by modifying a variable's address with `[0x112F29C90]` in Bit Slicer, there might be no pointer to the player's y location. Instead I might have to do `[0x112F29C90] + 0x4` if the player's location variables are 32-bit long.

Inspecting the register values of the instructions [[that access some data|Watching Variable Accesses]] is also a good way of finding pointers used to access a variable along with their offsets.
