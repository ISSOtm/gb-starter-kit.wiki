# ROM bank numbers

Games often need to know which ROM bank is loaded, but unfortunately, there is no register that can be read to tell that info; so the game has to do that itself.

The typical method is, for each bank switch, to write the ROM bank number twice: once to a variable (typically in HRAM) to keep track of which bank is now loaded, and once to the memory range that actually performs the write.<sup>1</sup>

This unfortunately costs two bytes and three cycles per bank switch, of which there can be a *lot* within a frame; so, instead, gb-starter-kit offers an alternative mechanism: **self-reporting ROM banks**.

Each ROM bank contains its own number, in a location consistent across all banks (`RomBank`).
The game can thus always read `RomBank`, and know which ROM bank is currently loaded&mdash;for free!

<sup>1</sup> <small>The order of the two operations matters, as doing them in the reverse order leaves a one-instruction window where an interrupt handler could fire and read the stale value from the HRAM variable!</small>
