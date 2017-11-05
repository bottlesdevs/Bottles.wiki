## The happy way
Run bottles through the terminal will give you access to the log of all the operations.  
Close Bottles, open the **terminal** and type `com.github.mirkobrombin.bottles` keep open the terminal and monitor the situation!

## The hard way (using wine debugger)
Wine debugger has several useful abilities, including the ability to generate backtraces, set breakpoints, and even disassemble code. It supports a subset of the gdb commands, especially the most common ones.   
For instance you can use info proc and info thread and then attach to a given process, which can be very useful for running backtraces on deadlocks.

## Attach to a process
First, open the bottle you want to use, then run the program (.exe). Once you start the program, start the debugger from his icon.
In the terminal (xtem) that opens, type:
```
info process
```
to receive the list of running jobs on the bottle, then connect the debugger by typing:
```
attach 0x<wpid of your process>
```
you will now be able to access program errors.

If the program has already failed, you can get the backtrace now. Otherwise, type in the winedbg prompt:
```
set $BreakOnFirstChance=0
cont
```
This ensures that the debugger will only break for unhandled exceptions, not for all of them (most are harmless). Now just wait for the program to crash and generate a backtrace.`

## Get a backtrace of all processes
If you just want to get a backtrace of all processes, including the failed program, without figuring out how to attach to it:
```
bt all
```