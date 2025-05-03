gb-starter-kit provides “shadow” registers, which are copied to the corresponding actual registers at the end of each frame (by [the VBlank handler]).
They are all defined in `src/lib/vblank.asm`, under similar names as the actual registers (e.g. `hLCDC` for `rLCDC`).

Note that the VBlank handler *always* copies values from a shadow register to the corresponding hardware register; if you see the value you wrote to a hardware register get overwritten, check if you're not forgetting to write to the shadow register.

The shadow registers are useful to avoid [tearing], and also when performing raster effects (since they restore the registers' values at the end of the frame).

If you're making a CGB-only game, it can be fine to remove the three shadow registers for DMG colour palettes.

## OAM

gb-starter-kit also provides a “shadow” *OAM*, following the same principles as the shadow registers described above.
However, unlike shadow registers, shadow OAM is *not* transferred automatically at the end of each frame!
Instead, to trigger a transfer, you must set `hOAMHigh` to a non-zero value (let's call it <var>$xx</var>); the shadow OAM buffer at the addresses `$xx00-xx9F` will be copied to OAM (via [OAM DMA]) at the end of the frame, and `hOAMHigh` reset to 0.

This “trigger” mechanism serves to avoid transferring a buffer while it is being written to, and also may save a little performance.
Though, for the former to hold, you should write `HIGH(TheShadowOam)` to `hOAMHigh` **after** you are done writing to it!

A suitably-aligned shadow OAM buffer is provided by `src/lib/header.asm`: `wShadowOAM`.
But feel free to create additional buffers if you need to!

[the VBlank handler]: VBlank-handler
[tearing]: http://en.wikipedia.org/wiki/Screen_tearing
[OAM DMA]: http://gbdev.io/pandocs/OAM_DMA_Transfer.html
