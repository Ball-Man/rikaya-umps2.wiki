# Interrupts
Interrupts have their own module. This module is very similar to the syscall/bp one. It contains a main handler called `interrupt` which checks all interrupt lines. If an interrupt is pending on one line, the handler should check the source of the interrupt(if it's an I/O device) and consequently call a specific handler.

However, since this phase only requires one interrupt, the main handler is currently managing only the required IL(line 1, local timer).

## Line 1
If an interrupt is pending on line one, the scheduler is called. The scheduler is part of a different module(called `scheduler`, how funny). For more info, check the `scheduler` wiki page.