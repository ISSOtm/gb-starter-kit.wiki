The VBlank handler fires at the end of every frame (thus, only when the LCD is on).

It is used to provide “services” to the rest of the game: for example, it's responsible for writing [the shadow registers](Shadow-registers), including shadow OAM, to the actual registers.

It also polls the joypad for input (and thus, updates `hHeldButtons` and `hPressedButtons`); to avoid oddities (buffered inputs...), it's recommended **to never turn the LCD off**.
Use `LCDMemcpy`, `LCDMemset`(`Small`), and `wait_vram` to access memory with the LCD kept on.

> [!NOTE]
> The VBlank handler tries to detect when your game is lagging, and **skips some steps** if so.
> For example, it does not update the joypad variables in order to avoid them changing in the middle of the game loop.
>
> To signal to the VBlank handler that your updates are done, call the `WaitVBlank` function (*you can use [the `rst` instruction](https://rgbds.gbdev.io/docs/v0.9.4/gbz80.7#RST_vec) for a slight size and speed improvement*).
> This will additionally put the CPU in [low-power mode](https://gbdev.io/pandocs/Reducing_Power_Consumption) until the VBlank interrupt occurs.

## Good additions

gb-starter-kit does not come with [a sound driver](https://codeberg.org/ISSOtm/fortISSimO/wiki/Drivers-comparison), but it is generally a good idea to update whatever sound driver you pick in the VBlank handler.

Preferably, do so after the `ei` mark, so that other interrupts can still fire while the sound driver is performing its updates.
