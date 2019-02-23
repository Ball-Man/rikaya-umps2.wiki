# Lists
Phase1 requires wide use of lists. Pcbs are arranged into queues(aka lists), trees(multiple lists) and a similar policy is applied for semaphores. Sure, we could implement some classic C-style linked lists, but this wouldn't be funny(right?). That's why we're using `linux/list.h`, a header file(coming straight out of the linux kernel) which contains inline functions and macros for list management.

## Pros
The linux kernel lists implementation have some pretty good pros:
* **Type clear**; usually a C-style linked list should be implemented from (almost) zero each time, since it generally uses pointers to link element, and the type of the pointer is different for every new project you're working on. The linux implementation for lists uses some wizardry to work completely independently from the data type we're linking.
* **Portable**; ok, the library comes from the linux kernel but this doesn't mean that only linux users can use it. Actually, it's very vanilla C code and would probably compile on any existing device with any C standard.

## Overview
Let's dive briefly into how this header works.

### List.h
First of all, we're using a copy of list.h from the kernel. This helps since for different versions of the kernel sometimes things change. The files is included in the project and contains all the functions and macros needed: [list.h](https://github.com/Ball-Man/umps2-project/blob/master/phase1/H/list.h)

### Create a list
First of all, if you want to manage a list, you have to *create* one. The modus operandi for linking entries requires the use of a single structure called `struct list_head`(defined inside `list.h`, of course). For the purpose of this page, let's assume we want to list together a data type defined by us and called `data`. `data` contains an integer and a character.

Our `data` would look like this:
```c
typedef struct data {
  int value;
  char letter;
  struct list_head list;  /* !!! */
} data;
```

Note how of course it contains one integer and one character(as stated before) but also one `struct list_head`. This is known as dummy element, or linker. `struct list_head` is defined in `list.h` as follows:
```c
struct list_head {
  struct list_head *next;
  struct list_head *prev;
};
```

Of course this means that we're actually managing bidirectional lists. So, assuming we have a couple of variables of type `data`, how do we create a list from them? First of all, the first element needs to be **initialized** with the following macro:
```c
struct list_head head;  /* Head of the list, known as sentinel element */

/* Initialize list */
INIT_LIST_HEAD(&head);
```

The sentinel is an empty element, whose goal is to keep track of the list even if empty(otherwise we wouldn't have any way of telling when the list is actually empty).

### Adding elements to the list
We can now start adding elements to the list. Let's assume we have our `head` from the previous script. Adding elements can be achieved in a couple of ways(`list.h` has multiple functions with slightly different effects). Let's take a look at the very first one:
```c
data d;  /* Element we want to add to the list */

/* Add element d to the list pointed by head */
list_add(&d.list, &head);
```

Note that the functions from `list.h` always work with pointers. Also, note how in order to put an element(of type `data`) into a list we need to specify the pointer to its `list` field(which we defined to be a `struct list_head` type). This is obvious if you look at how `struct list_head` is defined. In fact, it contains to pointers to more `list_head`s. This means that if you want to add an item, you have to add its `list_head` instead of itself directly.

### Scanning elements
First of all, scanning a list through `struct list_head` is going to give you just pointers to other `struct list_head`s. So, how do you access the actual list entry(aka the `data` type element?). This is done by the macro:
```c
struct list_head *element;
data *entry;
/* ... */

entry = list_entry(element, data, list);
```

`element` is the list_head element of which you want to get the actual list entry. `data` is the data type of the entry you want to get(`data` is also the struct we defined earlier). `list` is the name of the `struct list_head` element inside the `data` type(inside the `data` struct we defined, `list` is the name of the list_head element).


But that's not all. There's also an easy way to actually scan through the list. Normally, we would set up a for or while cycle. This is fine, but `list.h` defines a macro which helps us(*a lot*):
```c
/* ... */
semd_t *pos;

list_for_each(pos, &head) {
  /* ... */
}

```
In this example `list_for_each` is a macro expanded as a special for loop, which updates pos at each iteration. `haed` is the sentinel of the list we're cycling through.

In a common scenario, we would use `list_entry` to retrieve the complete data from `pos` and make whatever comparison/operation is needed(e.g. a *find* algorithm would use this mechanism).

### Removing elements
Removing an element is quite easy. First of all you have to retrieve a pointer to the `struct list_head` of the element you want to remove. This can be done in several ways depending on how the project is structured(e.g. with a `list_for_each`). Once done, removing the element can be done easily with:
```c
list_del(element);  /* Element is defiend as a pointer to struct list_head */
```
Note that `list_del` isn't asking for the list from which we want to remove the item. This is because `element` can easily remove itself from the list, not knowing from which one.

### More
There are a lot of other functions and macros very useful depending on your needs. However, there's no time to explain. This means you should check it out by yourself.