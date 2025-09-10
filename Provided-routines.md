## Basic memory manipulation

Routines for copying and clearing a range of memory are provided, called `Memcpy` and `Memset` respectively. (*These names are taken from the C programming language.*)

There are a couple variants of these functions:

- The `small` variants (`MemcpySmall` and `MemsetSmall`) are much faster than their “large” counterparts, but can only operate on up to 256 bytes at a time.
- The `LCD` variants (`LCDMemcpy`, etc.) can [safely access VRAM](https://gbdev.io/pandocs/Accessing_VRAM_and_OAM) even outside of VBlank.

Here is a matrix of which functions are provided:

Base function | <code><i>func</i></code> | <code><i>func</i>Small</code> | <code>LCD<i>func</code> | <code>LCD<i>func</i>Small</code>
--------------|--------------------------|-------------------------------|-------------------------|---------------------------------
**`Memcpy`**  | ✅                       | ✅ (`rst`-compatible)         | ✅                      | ✅
**`Memset`**  | ✅                       | ✅ (`rst`-compatible)         | ✅                      | ✅

*“`rst`-compatible” means that the function can be called using [the `rst` instruction](https://rgbds.gbdev.io/docs/gbz80.7#RST_vec), which is slightly smaller and faster.*

See in-line documentation comments in [`src/lib/memcpy_memset.asm`](https://github.com/ISSOtm/gb-starter-kit/blob/master/src/lib/memcpy_memset.asm) for more details and usage information. 

## Other routines

TODO: describe `src/lib/misc.asm`