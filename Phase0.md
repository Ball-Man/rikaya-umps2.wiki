# Phase0
This phase simply requires us to show how a component of the umps2 machine works. We chose the tape reader device, because I mean, why not?

## How to use
The setup required to use our test program isn't hard at all. It's just about including a couple of tapes in your machine configuration and then run the binaries(and of course, build the binaries). Anyway, I prepared a pre-configured machine with all the files needed in the directory called `phase0/VM`.

Everything you need to do is run a make(to build the binaries), open the file called `VM/machine.umps` (which is the virtual machine configuration file), turn it on and run the program. The output is shown on terminal0, so remember to open it up.

## Tests
We included two major tests to show how the tape device works:
(Keep in mind that we're using a tape block size of 4KiB)

### Reading test
The first one is the dumbest one. Makes sense to me. Basically it just reads the first tape from start to finish with some debug output as well. You can insert any tape on the first device, and this test will read its content as a collection of Cstrings.

### Indexing test
The second test is a bit more complex. It uses 2 tapes at the same time, also showing that multiple tapes can be instantiated and used at the same time. Let's give these 2 tapes names: the first one will be called 'dictionary' and the second will be called 'index'. The (virtual)physical devices for these tapes will be the 2nd and the 3rd device(while the first device will be used by the first test).

The dictionary tape is basically a tape similar to the one from the first test. Just a collection of strings on multiple blocks. I decided to create this tape instead of using the old one because, again, why not?

The index tape is structured on a single block(but could also be on multiple blocks honestly). Each byte is read as an integer(not a character, as happened before) and this integer is used to index the dictionary tape. The test will then print(always on terminal0) the content of the block indexed by the selected index. Example:
```
dictionary:
"Some words\0"(EOB)
"I like pizza\0"(EOB)
"The dark side of the moon\0"(EOB)

index:
1 3 2 (EOT)
```

The test program would print the following:
```
Some words                (index 1)
The dark side of the moon (index 3)
I like pizza              (index 2)
```

You can build your own test cartridges and do funny things, but I included a default dictionary and a default index.

The default index tape contains: 1 1 4 3 2 (in case you need to know) 