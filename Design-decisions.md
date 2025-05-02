This page catalogues some design decisions made while writing gb-starter-kit, and the rationale behind them.

## `-P` (or the lack thereof)

[The `-P` flag] could have been used instead of a `INCLUDE "defines.inc"` at the top of each source file.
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
MACRO org
    align 16, \#
ENDM

; ...

Memset:: org $10
```

(Though, keep in mind that this `org` does not create a new section, like it does with many other assemblers.)

## VBlank wait

The design of `WaitVBlank` may seem over-engineered, but it actually fixes an edge case where a VBlank can end up being missed if CPU usage is almost exactly 100%, or an interrupt fires with unfortunate timing.

[A more detailed explanation](https://gist.github.com/ISSOtm/7a7a082fb2d73b5e7c645e62571b352d#file-wait_vblank-asm-L12) is available for the curious.

## Automatic dependency discovery

This is the most core part of gb-starter-kit (and its sister project, gb-boilerplate).
It may also be controversial, because not only is it fairly involved, it is also somewhat fragile (triggering bugs in several versions of Make) and slow (needing to assemble each input file multiple times).

However, consider the alternatives:

- **Declaring the dependencies manually**
  
  This requires keeping track of dependencies in two places: where they're needed, and in the Makefile.
  While this generally works well when *adding* dependencies (because the build breaks otherwise), it's awfully easy to forget *removing* dependencies, especially since build artifacts tend to stick around&mdash;it has happened several times that the build breaks on someone else's machine because the committer's still had some file left over in `assets/`!

  It also means [huge dependency lists] cluttering the Makefile, hindering its readability.

- **Not declaring dependencies at all**

  > Reject Makefile  
  > Go back to shell script

  This is appealing due to its apparent simplicity, but it turns out that Make does a *lot* of heavy lifting: computing the dependency graph, instantiating pattern rules, coordinating parallel builds...

  Using bespoke shell scripts means you have to reinvent those wheels (I can assure you that you'll miss them; I have tried!), and ultimately that's *more* work.

  Plus it's eventually subject to the same downsides as the previous point.

This is not to say that Make is perfect, even for its purpose.
For example, I currently prefer [Redo] as a build system (but fewer people are familiar with it, so I'm hesitant to switch gb-starter-kit over to it), or [Ninja] (but it can't do dependency discovery).

So feel free to throw out the Makefile, and replace it with a build system you're more comfortable with!
(Heck, if you manage to make dependency discovery work with CMake, I'd love to see that 👀)

### `-MG`

One can point out that the [pret] disassemblies do not rely on RGBASM's [`-MG`] flag, instead on their own [`scan_includes`] script.
This avoids having to build the same file(s) over and over; so why not do the same?

The problem is that `scan_includes` is somewhat dumb due to its nature, and, for example, doesn't know about macros.
Thus, it's not suitable for this:

```asm
MACRO inc_character_portrait
    INCBIN "assets/characters/portrait.2bpp"
ENDM
    inc_character_portrait Marina
    inc_character_portrait Steve
```

This is fine for the pret projects because they've chosen not to do this kind of macro, but I do not feel comfortable making the same decision for the users of gb-starter-kit&mdash;especially because the error messages would not make it obvious to a newbie *which* kinds of dependencies are okay, and which aren't; much less *why*.

[tearing]: http://en.wikipedia.org/wiki/Screen_tearing
[parallax scrolling]: http://en.wikipedia.org/wiki/Parallax_scrolling
[The `-P` flag]: http://rgbds.gbdev.io/docs/rgbasm.1#P
[huge dependency lists]: http://github.com/gbdev/rgbds/blob/8cf6c5423a032aebbdc6ef49cb129524412a0e4e/Makefile#L52-L110
[Redo]: http://redo.rtfd.io
[Ninja]: http://ninja-build.org
[pret]: http://github.com/pret
[`-MG`]: http://rgbds.gbdev.io/docs/rgbasm.1#MG
[`scan_includes`]: http://github.com/pret/pokecrystal/blob/f480cb9e247a63e95aa353daef3ecd44fd526659/tools/scan_includes.c
