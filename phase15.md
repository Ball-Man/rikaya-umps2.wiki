# Phase 1.5
This phase is responsible mainly for the scheduler implementation. This means managing the timer interrupt(local or line) which is used as quantum.

Additionally, a system call is managed(terminate process). This is necessary since processes aren't ending on their own and need to explicitly terminate themselves.

## Given modules
Some modules are given by the course itself. These modules are mainly for utility and testing(e.g. `time`, `log`). Some other utility modules are defined by us(e.g. `init`) but have marginal usage. These modules won't be discussed here. This wiki is for the main features and highlights of the project.