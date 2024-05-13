## Documents
Search windows in Bit Slicer are documents. Any changes to a document are recorded such as: searching, removing variables from the table, changing the selected data type, etc.

One can save documents (`cmd`+`s`) and create new documents (`cmd`+`n`) just like any other document based application. Saving is especially useful for sending cheats to friends.

As a document based application, Bit Slicer brings goodies such as autosaving and versioning, being able to revert at any point in time.

## Frozen Variables
Freeze variables (*Variable -> Freeze Variables*) to prevent their values from changing. This works by writing a value to a variable every small interval.

These changes will persist when opening a saved document, but the user will have to check the 'active' checkbox on the variable for the freezing to occur.

## Active Variables

The active checkbox next to a variable can have different meanings based on context:

* If a variable is frozen which is indicated when the variable's value turns red, Active means the variable's value will be overwritten with a frozen value in short intervals.
* If a variable is a script, Active indicates that the script is running.
* Otherwise Active indicates the variable will be checked in the next narrowing search as long as it is not frozen and its data type matches with the selected data type to search. If no such variables are active, then an initial search will be performed instead.

*Variable -> Clear [Search] Variables* will clear all search variables (marked active) if any are available, otherwise if no search variables are available, then all variables are cleared.

When opening a document, scripts and frozen variables will never be active, meaning it's not possible for an automatic modification to occur without the user's permission.

## Labeled Variables

*Note: Labeled variables are only available in version 1.8, which is currently in alpha and development*

A variable can be assigned a custom label (*Variable -> Edit Variable Label…*), which can then be referenced by other variables or through [[Scripting|Accessing-labeled-variables]]. For example, if a label `PositionX` is assigned to one variable, a second variable can set its address to `label("PositionX") + 0x4` to reference it and set its address relative to `PositionX`. The second variable can then be optionally assigned a second label as `PositionY`.

Multiple variables can be selected and assigned custom labels for batch assignment of labels (*Variable -> Edit Variable Labels…*). Variables cannot share the same label, so when editing multiple variables, `$n` must be used as a placeholder that will be replaced with an incrementing index starting from 0. Batch assigning labels to multiple variables can be useful for providing them access through [[Scripting|Accessing-labeled-variables]].

Variables in the search window can also be dragged and dropped onto a variable that has a label to rebase them off the target labeled variable. These variable addresses will be automatically set to an address relative to the labeled variable address. If the variables being dragged do not have valid and distinct addresses, their new addresses will be assigned in an incremental fashion based on the target label variable. For example, if you create two new float variables with an invalid address `0x0` (*Variable -> Add Variable*) and drag & drop them onto a labeled float variable named `Foo`, their new addresses will be set to `label("Foo") + 0x4` and `label("Foo") + 0x8` respectively.

## Description Annotations
When searching for values, Bit Slicer tries to grab as much information from a variable as possible, and annotates the information in the variable's description column.

Let's start with one example:

	gCharacterLives, SkyCheckers __DATA (static), rw-

The different pieces of information are separated by commas. Let's look at them individually:

	gCharacterLives

This is the extracted debug symbol at the variable's memory address. Debug symbols are not always available and sometimes stripped out almost entirely, but when they are available, they can be very helpful. In this case, `gCharacterLives` is a variable for the number of lives every character starts out with.

	SkyCheckers __DATA (static)

This indicates a [Mach-O](https://developer.apple.com/library/mac/documentation/DeveloperTools/Conceptual/MachORuntime/Reference/reference.html) segment in memory where the memory address is located at. The memory address of the variable is located in `SkyCheckers __DATA segment`.

Here are two common segments one may encounter:

* `__TEXT` which contains executable code and data meant to be read-only or constant
* `__DATA` which contains writable data

`SkyCheckers` is the executable image described in this example. A target will have multiple executable images each having its own segments, so this is important to note.

This variable is also static. This means that this variable's relative memory location from `SkyCheckers` executable image will be the same after the program is terminated and re-launched again.

	rw-
	
This is guaranteed to be annotated in every variable's description from a search. This is the variable's [[memory protection|Memory-Protection]] attributes: `r` for read, `w` for write, and `x` for execute. `-` indicates an absence of read, write, or execute.

Let's look at one more example:

	Malloc Tiny, rw-

This variable is not located in a static segment. Instead, the variable was annotated by a tag called Malloc Tiny. Malloc indicates the memory is dynamically allocated and may not stay at the same location upon re-launch. Stack is another common example indicating the memory resides on the stack for temporary usage, and there are several other types of tags as well.

## Advanced Options

These options are hidden enough that people may miss seeing them.

* **Between Search** - Use "is greater than" or "is less than" operators and enter a second bounded value in the Below or Above field under the Search field.
* **Round Error (or Epsilon)** - Use "equals" or "is not" operators on a float or double search and enter a threshold that can be above or below the desired value under the Search field.
* **Ignoring Data Alignment** or specifying **Memory Address Markers** - See the gear button on bottom left of the window.