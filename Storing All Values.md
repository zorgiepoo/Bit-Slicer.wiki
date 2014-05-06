Bit Slicer allows one to 'Store All Values.' This allows a user to store a snapshot of a program's memory at a given time, and allows users to make searches that compare against those values. The difference is that instead of explicitly telling what value to search for, the values in memory currently are being compared against the values at the last snapshot taken.

For example:

1. My player's health bar is at full health. I take a snapshot by Storing All Values
2. I decrease my health by injuring myself. I search for all values that are less than the stored values (where I was at full health)
3. I heal myself to full health with a health pack. I search for all values that are equal to the stored values (where I was at full health)
4. Rinse and Repeat.

Searching this way is useful when one can predict how a value changes, but does not know the exact value.

Because one may want to store all values frequently, it is made available in the Tools menu as a shortcut (*command+g*).