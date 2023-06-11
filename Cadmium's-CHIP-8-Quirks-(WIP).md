_**Preamble:** There are various lists of quirks and different emulators and documents and tutorials list quirks in different ways. While I am all in favor of standardizing these as far as it is practical, Cadmium uses a more fine grained control to try to emulate the various historical variants of CHIP-8 as close as I manage to do. This leads to more quirks than typically are listed in other sources. Also my approach on when a quirk is _on_ or _off_ is more based on the change of the root of CHIP 8, as I define for Cadmium that everything the original COSMAC VIP CHIP-8 interpreter did is what defines the base-line and every deviation from that is the quirk. That leads to every quirk flag being `false` by my definition for original 1979 CHIP-8 behavior. There are also "quirks" in this list that are feature switches, but I try to make the actual variants mainly be made up of these flags and reduce the code that depends on the concrete variant enum/name as much as possible.
So all this does not mean this is the only correct way to do it, it is just the way I defined it in my own work, as I didn't want two only half orthogonal dimensions of _Quirks_ and _Flags_ and map everything to quirks, so please don't be mad at me._ ;-)

## List of Quirks and Description

This is a list of quirks that are supported by my current development version of Cadmium, the ones not in a release will be supported by a public version soon, alternative names often used in other source/emulators are given in parenthesis):

1. _**`8xy6`/`8xyE` just shift `Vx` ('shift' quirk)**_  
Originally CHIP-8 uses the value in Vy to shift it and store the result in Vx (not Vy), this quirk makes it ignore Vy and simply shift Vx.
1. _**`8xy1`/`8xy2`/`8xy3` don't reset `VF` ('logic' quirk)**_  
The original interpreter sets VF to the carry/borrow result of every math operation, even the logic ones (`8xy1`, `8xy2` and `8xy3`) where it is set to 0, but as this unnecessarily invalidates a usable register, modern variants have this quirk activated to keep that from happening.
1. _**`Fx55`/`Fx65` increment `I` only by `x`**_  
Originally the index register `I` was incremented while loading/storing registers from/to memory to the end value of `I + x + 1`, but the HP48 variants CHIP-48 and SCHIP1.0 introduced a change that resulted in `I + x`, only one or none of the _Load/Store increment_ quirks can be enabled.
1. _**`Fx55`/`Fx65` don't increment I (load/store quirk)**_  
Originally the index register `I` was incremented while loading/storing registers from/to memory to the end value of `I + x + 1`, but the HP48 variant SCHIP1.1 introduced a change that resulted in leaving `I` unchanged, only one or none of the _Load/Store increment_ quirks can be enabled.
1. _**Wrap sprite pixels (inverse of more common 'clipping' quirk)**_  
While every variant wraps the start coordinates from `Vx` and `Vy` to stay in the screen and clip all other pixels of a sprite outside the right or bottom border, some variants (e.g. XO-CHIP) expect the pixels to be wrapped to the opposite side.
1. _**`Dxyn` doesn't wait for vsync (inverse of the 'vblank' or 'display wait' quirk)**_  
The original COSMAC VIP waits for the start of the next frame before drawing sprite pixels to the actual screen, all HP48 based variants emulate this when not in extended (or hires) mode, limiting the draw rate to one sprite per frame at maximum.
1. _**Lores `Dxy0` draws 8 pixel width**_  
On the original interpreter setting the height to 0 doesn't draw anything at all, modern versions, starting from SCHIP1.1 use this to draw a sprite at the height of 16 pixels, this quirk enables it to draw 8x16 pixel sprites as the original SCHIP1.1 variant on the HP48SX, only one of _Lores `Dxy0` draws 8 pixel width_ or _Lores `Dxy0` draws 16 pixel width_ can be true.
1. _**Lores `Dxy0` draws 16 pixel width**_  
Same as _Lores Dxy0 is 8x16_ but drawing a 16x16 sprite, for example used in XO-CHIP, only one of _Lores `Dxy0` draws 8 pixel width_ or _Lores `Dxy0` draws 16 pixel width_ can be true.
1. _**`Dxyn` uses SCHIP1.1 collision**_  
The SCHIP1.1 interpreter on the HP48SX doesn't return 0 or 1 based on the collision check, but instead in case of a collision the result is the number of rows a collision appeared in plus the number of rows clipped at the bottom border.
1. _**HP SuperChip lores drawing**_  
Interpreters on the HP48 use an LCD with 131x64 pixel resolution, and draw always in 128x64 pixel physical resolution. In 64x32 modes the coordinates are doubled internally and the pixels drawn are 2x2 physical/hires pixel on the screen. To reduce overhead, the lores modes actually only draw and collision check on the even rows (starting to count rows at 0), and copy the affected part of the even row to the odd row on screen. This copy is done from `x & 0x70` up to, but excluding `(x & 0x70) + 32`, where x is the doubled value of Vx.
1. _**Half pixel lores scrolling**_  
This enables an SCHIP scroll behavior that scrolls half the pixels in lores than in hires mode (actually from the point of view of the calculator all scrolls are simply the same distance, but in hires pixels, leading to half the distance visually in lores pixels).
1. _**Mode change clear**_  
Makes the `00FE` and `00FF` opcodes clear the screen, like on SCHPC or XO-CHIP, in contrast to SCHIP1.x on HP48SX.
1. _**`Bxnn`/`Jump0` uses `Vx` (jump quirk)**_  
On the HP48SX the variants CHIP-48, and SCHIP1.x had a different behavior for the `Bnnn` opcode making it in fact a `Bxnn` opcode where the jump is to `XNN + Vx`, instead of `NNN + V0` making it even harder to use.
1. _**128x64 hires support**_  
This quirk enables support of the 128x64 mode and as such is needed by all other quirks that need that mode.
1. _**Only 128x64 mode**_  
This enforces the emulator to start in 128x64 mode and not have an opcode that allows the program to change it. It is mainly used for the CHIP-10 mode.
1. _**Multicolor support**_  
This enables color plane handling as used in XO-CHIP or HyperChip64.
1. _**Cyclic stack**_  
This makes the stack pointer wrap around. It is a behavior of the _Fish'n'Chips'_ emulator and some (very few like a Snake variant from 2014) games only work with it.
1. _**Has 16 bit addresses**_  
By default the memory is limited to 4k, this quirk enables 64k address space like XO-CHIP supports it.
1. _**XO-CHIP sound engine**_  
Enable XO-CHIP sound generation instead of the buzzer.
