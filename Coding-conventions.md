# Coding conventions
In order to keep a clean and sexy code we define very strict rules that you should follow if you're working on this project.
### Comments
Comments should be used at least for each function declaration. A brief line saying what's the purpose of the function will be enough. Also, use comments every time you're doing something smart but barely understandable. Something like:
```c
int i = 1;
/* This line prints A */
printf("%c", (4259839 + i) >> 16);
```
I wouldn't guess it if you didn't tell me.  
Also, comments in ISO C90 must be in the form: `/* Comment */`. The common C++ style comments `//` aren't allowed(try if you want but the compiler will kick you).  
As a rule of thumb, always start your comment with a space and uppercase letter(as I did for my comments up here).

Also, multiline comments should follow this specific style:
```c
/* This is a
 * multiline comment,
 * hope you like it
 */
```
As you can probably see(if you're blind, I'm sorry) All the `*` are on the same column. Also the closing `/` is on a newline.

### Includes
Never include something you don't need. Never include `.c` files. `.e` and `.h` files exist for this purpose. Always use the `<>` version of the include. e.g.
```c
#include <module.e>
#include <constants.h>

/* This is wrong */
#include "module2.h"
```

### Variables and functions
Always use lowercase and underscores for any kind of variable and any kind of function(doesn't matter if public, private, static or whatever).
e.g.
```c
extern void sample_fun() {
  int variable = 1;
}
```
Note that in ISO C90 all the variables of a function should be declared at the beginning of this same one. This means something like this is not possible:
```c
for (int i = 0; i < N; i++)
  /* Code */
```
Because `int i` has to be declared at the top of its function. For loop will then look more like:
```c
void foo() {
  int i;
  /* Code */
  for (i = 0; i < N; i++)
    /* More code */
}
```

### Constants and types
Constants should always be completely uppercase with underscores. Types should be lowercase with a trailing `_t`. Exception made for the bool type, called simply `bool`. e.g.
```c
#define THIS_IS_A_CONSTANT 0
typedef int int32_t;
```

### Spaces and tabs
*VERY IMPORTANT*: whatever text editor you're using, set the tab size to 2 spaces, and set it to always print spaces instead of tabs. I don't want freaking TABS in this code. If I ever find one... joking, nothing happens, but try not to insert tabs.  
Exception is made of course for the Makefile, where if you don't use tabs nothing will work.
