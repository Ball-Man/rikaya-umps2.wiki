# System Calls/Breakpoints
Syscalls and bps are managed by their own module, called `sysbp`. `sysbp` contains a general homonymous handler which is supposed to analyze the cause register and run a specific handler for the given sys/bp. This means that a different function for each system call exists.

Since the only system call we're managing in this phase is SYS3, only the function `sys3` will be present.

## SYS3
AKA terminate process. This syscall accepts no additional information and just terminates the current process, removing it from the (eventual) queue (and doing so with his tree too). The removed pcbs are not returned to the free pcb list. This is an arbitrary choice, which isn't really game changing in this phase but will probably change in the next one.

The PCB layer(from phase1) provides the necessary tools.