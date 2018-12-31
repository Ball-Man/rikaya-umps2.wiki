# Tape
The tape device is one of the supported ones by umps2. It's a readonly device, divided into blocks of the same size(standard size of a block is 4KiB).

## Structure
The tape is strctured as a... tape. Once the tape is 'inserted' into the machine, a (virtual) head can start sequentially reading its content. Hot spots on the tape are marked by (you guessed it) markers which can be read by the head. The first marker is Tape Start(**TS**) and the last one is End Of Tape(**EOT**). Each block is delimited by one of two different markers: End Of Block(**EOB**) and End Of File(**EOF**).

### End Of Block
Since multiple files can be stored inside a tape, if a file exceeds the block size(typically 4KiB) it will occupy at least two or more blocks. When you encounter a **EOB** marker, it means that the file stored in the previous block exceeds the block size, so it's being broken into multiple blocks.

### End Of File
**EOF** is ALSO a block-ending marker, but with a specific meaning. When an **EOF** marker is met, it means that the previous block was the last for this specific file. This also means that the next block will contain a new file(since the last one is now complete).

For more info about the device read chapter 5 of [this](http://www.cs.unibo.it/~renzo/so/princOfOperations.pdf) document.

## Tape module
The tape module(tape.h, tape.e, tape.c) defines the following public members(we're not discussing private members):

type | description
-- | --
`tapereg_t` | Alias for `dtpreg_t`, it's actually easier to understand that it represents a tape register.

function | description
-- | --
`tapereg_t *tape_get(uint8_t index)` | Returns the tapereg associated with the specified integer number(from 0 to 7). Umps supports up to 8 parallel tape devices.
`uint32_t tape_readblock(tapereg_t *tape, void *mem)` | Reads the next block on the specified tape and saves the content in the mem pointer.
`uint32_t tape_rewind(tapereg_t *tape)` | Resets the specified tape(head to TS).
`uint32_t tape_skipblock(tapereg_t *tape)` | Skips a block on the specified tape(without reading its content).
`uint32_t tape_backblock(tapereg_t *tape)` | Skips to the previous block on the specified tape(without reading any content).
`bool tape_ts(tapereg_t *tape)` | Is the given tape at its start? (Note that `bool` is just an alias for `uint8_t`)
`bool tape_eot(tapereg_t *tape)` | Has the given tape reached the end?
`bool tape_eof(tapereg_t *tape)` | Has the given tape reached the end of a file?
`bool tape_eob(tapereg_t *tape)` | Has the given tape reached the end of a block?

## Creating a tape
In order to READ a tape you need to POSSES a tape. Of course we're not talking about real tapes here, but virtual ones. This means you need a virtual way to create a tape. The old fashioned way would be coding your own *cartridge creation tool* which... isn't too hard actually. Tapes are basically files concatenated to each other with some padding zeroes and some control bytes. Anyway, it's probably much easier to just use someone else's tool(this sounds like lazy propaganda, I know, but that's what being a programmer is about).

Chances are that with your umps2 installation, also some useful tools were installed. The tool used to create tapes is called `umps2-mkdev` and its syntax is the following:
```
umps2-mkdev -t cartridge_name [files]
```
Just running this command will create a cartridge called `cartridge_name` containing all the specified files(if no file is specified it'll just be an empty cartridge, which is sad).