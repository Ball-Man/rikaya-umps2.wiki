# PCB
*Process Control Blocks* are one of the two main data types we're using in this phase of the project. 

## Definition
They're defined as:
```c
typedef struct pcb_t {
  /* Queue/List management */
  struct list_head p_next;

  /* Tree management */
  struct pcb_t* p_parent;
  struct list_head p_child;
  struct list_head p_sib;

  /* Data */
  state_t p_s;
  int priority;
  int *p_semKey;
} pcb_t;
```

Every pcb represents one process in the system. Initially, a finite number of pcbs are created(in our project MAX_PROC = 20). This means that our OS will have a maximum of MAX_PROC(20) concurrent processes.

This is like a system where you can have maximum 20 programs running at once.

## Free list
When a pcb is unused(it's running no program) it's kept inside a list called free list. This is where the system will search for unused pcbs to use when a process wants to start. When a pcb is needed, it's removed from the free list and inserted into a queue and/or a tree.

## Queues
Pcbs can take part to queues. Queues are just lists managed in a special way(FIFO policy). What are these queues? This is defined in the next section of the wiki(about *semaphores*).

## Trees
Pcbs can take part to trees too. This can be seen right in the definition of `pcb_t`. In fact there are three elements inside the struct whose task is to manage the pcb's tree.

### Structure
The tree structure is as follows: Every pcb has a **parent**. This is simply represented by a pointer to the parent pcb.

Also, every pcb has a list of **children** and a list of **siblings**. How these are managed is interesting: The list of children of one pcb is *also* the list of siblings of its own children. This happens because when we add one pcb as child of another, we link the child's sibling list to the parent's child list(in fact, both children and siblings lists are `struct list_head` which means that we can easily link them thanks to `list.h`). This means they are basically the same list(which makes sense, since my siblings are also the children of my parent).

![Structure of a tree of pcbs](http://ballman.altervista.org/umps/pcb_tree.png)