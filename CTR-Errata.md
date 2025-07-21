# Errata for Cowgod's Technical Reference

_First of all a disclaimer: I in no way want to dwarf the effort put into the resource, it has a really nice structure and was the staple of so many people going into CHIP-8 implementation. I still think it is a great collection and is to be seen in the time it was made, when there was neither the great CHIP-8 test suite by Timendus to verify implementations, nor clearer documentation about the differences of the historical main variants that imho drove CHIP-8 and helped to let it survive until today, so it for sure has a big part in making people implement CHIP-8 dialects over the years, and I am really thankful for that._

_This was originally posted as a reply on Reddit and I put it up here as a reference when people ask for clarification about some things in CTR._

# Math opcodes

The most prominent issue is the wrong `>` check given at the 8xy5/8xy7 which ignores that subtracting equal numbers needs no borrow, so `>=` would be needed. Also overall the `8xy4`-`8xyE` are described to first set `VF` then `Vx`, which breaks any time `x` is `F` and also most of the times when `y` is `F`, as in case of a conflict on `x` the result must be the flag not the math result, and in case of `Vy` the operation still needs to work after setting `VF`. A common approach to implement this, is to first calculate the flag result into a temp, then set `Vx` to the math result, then set `VF` to that temp, this way the order is always correct and any `x`/`y`/`F` conflict doesn't harm the result.

# General Issues

The reference recommends to not use `VF` otherwise, which is a nice recommendation for game devs, but a bit misleading one for interpreter devs as some games do use it, and it enhances the risk of getting the math opcodes wrong as one assumes the conflict would not happen.

Same goes for the part saying that opcodes should start at even addresses, which rarely is true for 90s programs that often have an id string after a jump and so often continue at an odd address, and is not even valid for 70s ones, there are a bunch that jump to odd addresses, CHIP-8 simply doesn’t care.

# Fx0A

It’s incorrect that Fx0A waits for a key to be pressed, it waits for one to be released, and there are games breaking by ignoring this, especially when using multiple Fx0A back to back, as they trigger all together (there are a few that would e.g. skip the `GAME OVER` screen because of that).

# Mixture of Variants

It refers to what it describes as "standard CHIP-8" and points out that CHIP-48/SuperChip is a todo, but the behavior of 8xy6/8xyE described is the one of CHIP-48/SuperChip, not regular CHIP-8.

It doesn’t describe other quirks like resetting VF to 0 on 8xy1-8xy3, or the increment of I on Fx55/Fx65 either, so fits CHIP-48/SuperChip in that regard, but the Bnnn described is of classic CHIP-8 not CHIP-48/SuperChip, so it invented a mixture of them.

# Dxyn

It’s describing Dxyn with „if the sprite is positioned so part of it is outside the coordinates of the display, it wraps around to the opposite side of the screen“ but neither classic CHIP-8 nor CHIP-48/SuperChip have this behavior, they clip, and wrapping leads to various errors. Instead only the starting location of a sprite is wrapped, which the reference doesn’t mention. XO-CHIP and the Mega8 variant MegaChip implementations where the first deliberately wrapping subsequent pixels of a sprite.

# Masking of Lower Nibble

It would be nice to mention for Ex9E, ExA1 and Fx29 that the value from Vx must be masked with 0xF as only its lower four bits are used for the opcode and programs exist that fail without it (or crash the interpreter) and all three CHIP-8, CHIP-48 and SuperChip only use the lower for bits, and it’s mentioned in the original CHIP-8 documentation from the COSMAC VIP (there it strangely is named "LSD" - "Least Significant Digit").

