# Phase1
Phase1 of this project is about the first layer of the six proposed by Dijkstra in [THE multiprogramming system](https://en.wikipedia.org/wiki/THE_multiprogramming_system). This means: management of processes' queues and semaphores' lists.

## Structure
The project is divided in two different modules, one about the Process Control Blocks, which can take part to lists(mostly queues) and trees, and one about the semaphores, which can take part to lists(list of free semaphores and Active Semaphore List).

## Conventions
About the defined coding conventions, some naming rules may be ignored during this phase. This is due to the existence of a very detailed assignment doc which mentions specific names(that unfortunately are not conformed to our rules). I consider very important sticking to the assignment instead of being creative, so I'm officially sacrificing our conventions for the sake of the docs.

### More about the docs
Also, note that since the assignment was *very* detailed also about the functions' features, we are totally sticking to what it says. If something isn't specified, we're not doing it since *not required*. Everything and only what is written in the docs will be implemented.

## Modules
As stated before, phase1 is structured in two main modules. The **pcb** module and the **semd** module. However, for testing purposes some modules from phase0 might be included(**terminal** is probably one of them, since testing is much easier with quick and easy terminal output).
