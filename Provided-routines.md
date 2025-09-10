## Memcpy/Memset
Various routines are provided for data manipulation in memory. These are referred to as Memcpy and Memset. Memcpy is for copying a chunk of data from one area in memory to another. Memset is for setting all data in a specific area in memory to the same constant value (e.g. zero out all data from address $C000 to $C100). These routines are not exclusive to the starter kit and have their counterpart in other programming languages' standard library (see [here](https://en.cppreference.com/w/cpp/string/byte/memcpy) for an example in C++).

A couple variants of Memcpy and Memset are provided. The first variant is the *small* variant. The *small* variant can be used when the amount of bytes to copy is less than or equal to 255 bytes (and in this case its use is recommended in order to save CPU cycles). The second variant is for safe LCD-use. The LCD variants are the same as those described above but are safe to use with addresses in VRAM at any time (even outside of VBlank). 

See [in-line documentation](https://github.com/ISSOtm/gb-starter-kit/blob/master/src/lib/memcpy_memset.asm) for more details and usage information. 

## Other routines
TODO: describe `src/lib/misc.asm`