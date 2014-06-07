##Document Windows
Search windows in Bit Slicer are documents. Any changes to a document are recorded such as: searching, removing variables from the table, changing the selected data type, etc.

One can save documents (*command+s*) and create new documents (*command+n*) just like any other document based application. Saving is especially useful for sending cheats to friends.

As a document based application, Bit Slicer brings goodies such as autosaving and versioning, being able to revert at any point in time.

##Frozen Variables
Freeze variables (*Variable -> Freeze Variables*) to prevent variable's values from changing. This works by writing a value to a value every small interval.

These changes will persist when sending opening a saved document, but the user will have to check the 'active' checkbox on the variable for the freezing to occur.

##Active Variables

The active checkbox next to a variable can have different meanings based on context:

* If a variable is frozen which is indicated when the variable's value turns red, Active means the variable's value will be overwritten with a frozen value in short intervals.
* If a variable is a script, Active indicates that the script is running.
* Otherwise Active indicates the variable will be checked in the next narrowing search as long as it is not frozen and its data type matches with the selected data type to search. If no such variables are active, then an initial search will be performed instead.

When opening a document, scripts and frozen variables will never be active, meaining it's not possible for an automatic modification to occur without the user's permission.