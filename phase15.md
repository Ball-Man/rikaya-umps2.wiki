# Phase 1.5
This phase is responsible mainly for the scheduler implementation. This means managing the timer interrupt(local or line) which is used as quantum.

Additionally, a system call is managed(terminate process). This is necessary since processes aren't ending on their own and need to explicitly terminate themselves.