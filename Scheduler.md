# Scheduler
The scheduler module defines a couple of useful functions related to the system scheduler for processes(such as `scheduler_init`, used to correctly initialize the pcb lists) as well as the main `scheduler` function, which manages the context switch and the aging for all the processes.

## ready_queue
A `struct list_head` called `ready_queue` is defined as extern in this module. This queue contains all the processes currently running(we only have one processor, this means that only one process can be run at a time. The other processes in the queue are waiting for the scheduler to give them control).

*Note*: the first process in the queue is most likely the one which is being executed and has control over the processor. The current process is never removed from the queue. When the scheduler gets control, the current process is removed and then immediately reinserted into the `ready_queue`, causing it to be scheduled and most likely give some control to other processes in the queue.

## scheduler_init
This function initializes the `ready_queue` and the `cur_proc`, which is an extern variable where the pointer to the current executing process's pcb is stored.

## scheduler
The core of this module. The `scheduler` function is called by the interrupt module every time the local timer ends. When this happens, the scheduler will reinsert the current process in the ready queue(if there was one), restoring its original priority. It will then read the next process waiting in the queue(the one with the highest priority), age all the other processes(avoid starvation), set the local timer to the correct time slice(3 ms) and finally transfer control to the selected process.

## scheduler_add
This function allocates a new pcb with the given data(PC, priority and `n`). The `n` argument is used to calculate the SP for this specific process(probably going to change in the next phase). The newly allocated pcb is then put in the `ready_queue`.

*Note*: the newly created pcb has kernel mode on, vm off and all interrupts enabled. There is one exception though: the IL 7 is (temporarily) masked. This is because the interrupt module isn't handling IL 7 yet(phase2) and since line 7 is the terminal one, using the terminal is constantly triggering this interrupt. This mask will be erased in the next phase, with full interrupt support.