The VBlank handler fires at the end of every frame (thus, only when the LCD is on).

It is used to provide “services” to the rest of the game: for example, it's responsible for writing [the shadow registers](Shadow-registers), including shadow OAM, to the actual registers.

It also polls the joypad for input (and thus, updates `hHeldButtons` and `hPressedButtons`); to avoid oddities (buffered inputs...), it's recommended **to never turn the LCD off**.
Use `LCDMemcpy`, `LCDMemset`(`Small`), and `wait_vram` to access memory with the LCD kept on.

## Good additions

gb-starter-kit does not come with [a sound driver](https://github.com/ISSOtm/fortISSimO/wiki/Drivers-comparison), but it is generally a good idea to update whatever sound driver you pick in the VBlank handler.

Preferably, do so after the `ei` mark, so that other interrupts can still fire while the sound driver is performing its updates.
