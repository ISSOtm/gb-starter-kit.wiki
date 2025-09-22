The starter kit provides two variables defined in [the VBlank handler](https://github.com/ISSOtm/gb-starter-kit/wiki/VBlank-handler) for polling player input: `hHeldKeys` and `hPressedKeys`. `hHeldKeys` represents the keys that have been held for longer than one frame, and `hPressedKeys` represents keys that were just pressed this frame. Each bit in these variables represents a different button (a set bit meaning it is pressed or held). In order from [most significant bit](https://en.wikipedia.org/wiki/Bit_numbering) to least, the bits represent: Down, Up, Left, Right, Start, select, B, A. Holding Up+Down or Left+Right is treated as if neither was held.

There are multiple ways to use these variables to poll input, this tutorial will show one efficient way of doing so. We will use the `PAD_*` constants provided in [hardware.inc](https://github.com/gbdev/hardware.inc) to [mask](https://en.wikipedia.org/wiki/Mask_(computing)) the `hHeldKeys` variable:

```asm
.pollButtons
   ; Check for A button hold
   ldh a, [hHeldKeys]
   and PAD_A ; bitwise and the A register with %000000001 (masking)
   jr nz, .aIsHeld

   ret ; return if not held (optional, you decide what to do if not held)
; ...
.aIsHeld
   ; Define what happens when A is held here
```

Note that you may also reverse the logic (`jr z, .notHeld`) and then define what to do if the button is not pressed -- this can be useful in your game loop for polling every button, one after another (when you've verified that one is not pressed, check other relevant buttons). 

Note also that you could instead use the `bit` instruction and `PAD_B*` constants to essentially do the same thing as above. The difference is that while the `bit` instruction takes two CPU cycles, the `and` instruction takes only one (every cycle counts!). 