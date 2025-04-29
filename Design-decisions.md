This page catalogues some design decisions made while writing gb-starter-kit, and the rationale behind them.

## Shadow registers

Why write to some variables instead of writing to hardware registers directly?
There are actually a couple of reasons.

- ### Tearing
  
  Writing to a hardware register makes the modification apply instantly, or close to that.
  This would almost always cause some kind of [tearing], which is not desirable.

  Writing to a hardware register instead buffers the modification until VBlank, i.e. between frames&mdash;thereby eliminating tearing.

- ### Raster effects

  Raster effects involve modifying the registers mid-frame; for example, modifying `SCX` to create [parallax scrolling].
  Typically, you also want to restore the “default” value at the beginning of the following frame.

  The shadow register holds on to its value even as the hardware register is modified, and automatically restores the hardware reg for the beginning of each frame!

It does take a little getting used to, but I think the pros outweigh that con.

## Doc comments

TODO

## `align 16`

Some sections have their addresses fixed via `align 16, <addr>` directives instead of setting the address of the section itself directly.

This is because the goal is to set the address of a particular label, not the section itself.
Here is an example:

```asm
SECTION "Memset", ROM0
Memset.loop
	ld a, d
Memset:: align 16, $10 ; Suitable for `rst Memset`.
```

It would have been possible to write `SECTION "Memset", ROM0[$10 - 1]` instead, but I believe this muddies the indication that it is `Memset` that we want at that particular address.
Putting it another way: I prefer putting related information on the same line when possible.

If you prefer some alternative syntax, you can do so via the power of `EQUS`:

```asm
def org EQUS "align 16,"

; ...

Memset:: org $10
```

(Though, keep in mind that this `org` does not create a new section, like it does with many other assemblers.)

## `-P` (or the lack thereof)

[The `-P` flag] could have been used instead of a `INCLUDE "defines.asm"` at the top of each source file.
However, this was deemed too obscure/“magical” to be included in a newbie-friendly project template.

While it will not be included in gb-starter-kit for that reason, if you feel like you understand `-P` and are comfortable with it, by all means: go ahead and use it!

[tearing]: http://en.wikipedia.org/wiki/Screen_tearing
[parallax scrolling]: http://en.wikipedia.org/wiki/Parallax_scrolling
[The `-P` flag]: http://rgbds.gbdev.io/docs/rgbasm.1#P
