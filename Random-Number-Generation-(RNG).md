
It's really common to want some randomness, so gb-starter-kit provides a Pseudo-Random Number Generator (PRNG).

To generate a random number, call `rand` (from `src/lib/rand.inc`).
(See that file for documention of that function's interface.)
That PRNG loops around after 4294967296 calls.

It's inadvisable to rely on `DIV` for RNG, as it's easy to correlate consecutive values (the most well-known example is the first generation Pokémon games being unable to generate some stat distributions).
However, you may find more success in using `DIV` for seeding the PRNG.

## Seeding

Seeding is done by writing to the four bytes at `randstate`.
Note that 

Note that execution is entirely deterministic, so your only source of randomness is the player!
For example, you can count the number of frames before the first input is made, and read the value of `DIV` at that time.

For example:

```asm
Intro::
	xor a
	ld [randstate], a
	ld [randstate+1], a
	ld [randstate+2], a
	ld [randstate+3], a

	; ...

.loop
	rst WaitVBlank
	call rand ; Cycle the RNG while the intro is running.

	; ...

	; Skip the rest of the intro if either A or Start is pressed.
	ldh a, [hPressedButtons]
	and PADF_A | PADF_START
	jr z, .loop

	; Add a bit of extra entropy by sampling DIV.
	ldh a, [rDIV]
	ld [randstate], a
```

You may also consider:

- Seeding the PRNG *again* when creating a new save file / begin a new game / etc.
- Saving `randstate` in your save file
- RNG manipulation *can* be a good thing if it's not too easy to perform&mdash;plenty of speedruns can attest to that!
