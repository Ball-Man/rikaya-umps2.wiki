# Project structure
Let's discuss how the project is structured.
Each phase goes on a unique subdirectory, typically called `phaseN` where N is a number(not necessarily an integer). Each subdirectory is treated as a different subproject made up by this specific elements:
 - a `H` directory, containing definitions of constants and types(.h files);
 - a `E` directory, containing definitions of public functions(.e files);
 - a `C` directory, containing the sources(.c files);
 - a `LIB` directory, containing statically compiled libraries(.o files) which will be automatically linked to the compiled sources;
 - a `Makefile` which contains all the rules to build any project observing this same structure;
 - `.gitignore`, `README.md` for git/github usage.

## Setup you Makefile
Once you've downloaded the project, chances are that you won't be able to build it due to 'unrecognized' compiler and linker. This is due to the necessity of a cross compiler. This project's default choice is the `gcc-mipsel-linux-gnu` package from apt repos(if you have a debian-based repo you can easily install it via `apt install`). Anyway, if your cross compiler differs from this one, you simply have to change the first variable in the Makefile, called `XT_PRG_PREFIX` and set it to your specific prefix.

## H directory
Inside the H directory there should never be any variable or function declaration/definition. All the files here should be `.h`, with a proper header guard observing this pattern:
```c
#ifndef PHASEX_FILENAME_H_
#define PHASEX_FILENAME_H_

/* Code... */

#endif

```
Note the empty line at the end. This is not optional.
Every h file should only contain constants and types definitions(basically, `#define` and `typedef`). 
Note that all types should be completely lowercase and a trailing `_t`.  
e.g. `type_t`.  
The exception to this rule is the `bool` type, which can be defined with its common name.  
All constants should be completely uppercase with eventual underscores.  
e.g. `THIS_IS_A_CONSTANT`.

## E directory
Inside the E directory goes the prototype for everything that is public. This includes functions and variables. All the files should be `.e` and the structure should be as follows:
```c
#ifndef PHASEX_FILENAME_E_
#define PHASEX_FILENAME_E_

extern int ex_variable;
extern void example_function();
extern void example_function2();

#endif

```
Note our old friends, the header guard and the empty space(yes, `.e` files are basically headers like any other. We call them E which means extern because everything that is declared inside them should be extern).
*Important*: the `extern` keyword has no effect to function declarations. This is because the compiler automatically treats all the function declarations as extern. We're putting it in anyway to be more specific(also we're working with an unoptimized version of the compiler, and we're trying to help him as we can).  
All the name for functions should be completely lowercase with eventual underscores:  
e.g. `example_function`.  
Same is for variables.

## C directory
The C directory contains all the actual sources. While headers contain just a small fraction of the real program(they're not even compiled, they actually just descriptors of the code structure) the `.c` files contain the real code. The golden rule is: there is always(almost) a `.c` file in `C` for each `.e` file in `E`.

### Private functions and variables
The `.e` files contain the extern declarations, which are to be considered public(referring to the OOP meaning of public member of a class). Everything that we want to be private to the module itself(functions that we don't want to be used outside that specific module, because maybe they're just helper function and not meant to be used by the user) should be declared directly inside the `.c` file using the `static` keyword. Since `static` also has a slightly different meaning if used *inside* functions, it's recommended to define a constant `HIDDEN`, which we can use instead of static when we're defining private members.  
This can be done easily: `#define HIDDEN static`.

### Public functions and members
Of course the `.c` file should also provide a body to all the extern definitions found in the `.e` file. This is the 'standard' behaviour of a source file in a C project and should be well known to everyone who has ever programmed in this language.

### Sample
Here's a sample template for a `.c` file:
```c
#include <module.e>
/*  Eventual constants needed by the functions */
#include <module.h>

HIDDEN int hidd_var = 0;

HIDDEN void hidd_fun() {
  /* Code... */
}

/* This is a public function */
extern void example_function() {
  /* Code... */
}
```

## LIB directory
Every `.o` static library which is put inside this dir will be linked to the compiled sources of the project. This is used to link standard umps libs like `libumps.o`.  
*Important* once the project is set, don't touch, rename or move what's inside here if you don't know what you're doing.