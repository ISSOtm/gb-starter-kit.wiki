This page catalogues some design decisions made while writing gb-starter-kit, and the rationale behind them.

## `-P` (or the lack thereof)

[The `-P` flag] could have been used instead of a `INCLUDE "defines.asm"` at the top of each source file.
However, this was deemed too obscure/“magical” to be included in a newbie-friendly project template.

While it will not be included in gb-starter-kit for that reason, if you feel like you understand `-P` and are comfortable with it, by all means: go ahead and use it!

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

Functions are documented using a style some might find peculiar.
It is reminiscent of Javadoc, but not really intended to be parsed by tools.

Instead, I find that such a style helps the eye latch onto that information; when calling a function whose purpose I already remember, I tend to only need a refresher on the parameters, not the whole API.
Being able to hone in on the `@param`s helps get that done more quickly, instead of having to parse the entire doc comment.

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

## VBlank wait

The design of `WaitVBlank` may seem over-engineered, but it actually fixes an edge case where a VBlank can end up being missed if CPU usage is almost exactly 100%.

[A more detailed explanation](https://gist.github.com/ISSOtm/7a7a082fb2d73b5e7c645e62571b352d#file-wait_vblank-asm-L12) is available for the curious.

[tearing]: http://en.wikipedia.org/wiki/Screen_tearing
[parallax scrolling]: http://en.wikipedia.org/wiki/Parallax_scrolling
[The `-P` flag]: http://rgbds.gbdev.io/docs/rgbasm.1#P
