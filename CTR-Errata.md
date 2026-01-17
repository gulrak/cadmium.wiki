# Errata for Cowgod's Technical Reference

_First of all a disclaimer: I in no way want to dwarf the effort put into the resource, it has a really nice structure and was the staple of so many people going into CHIP-8 implementation. I still think it is a great collection and is to be seen in the time it was made, when there was neither the great CHIP-8 test suite by Timendus to verify implementations, nor clearer documentation about the differences of the historical main variants that imho drove CHIP-8 and helped to let it survive until today, so it for sure has a big part in making people implement CHIP-8 dialects over the years, and I am really thankful for that._

_This was originally posted as a reply on Reddit and I put it up here as a reference when people ask for clarification about some things in CTR._

# Math opcodes

## Wrong Borrow Handling
The most significant mistake is in the borrow check for `8xy5` and `8xy7`. The reference uses `>` when it should use `>=`. Subtracting equal values does **not** borrow, so the flag must indicate “no borrow” in that case. Concretely: for `8xy5` (`Vx = Vx - Vy`), set `VF = 1` when `Vx >= Vy`, otherwise `VF = 0`. For `8xy7` (`Vx = Vy - Vx`), set `VF = 1` when `Vy >= Vx`, otherwise `VF = 0`.

## No Indication of Vx/VF Order Issues
A second, overall issue affects all opcodes `8xy4`-`8xyE`: the document says to set `VF` before writing `Vx`. That ordering is unsafe. It breaks whenever `x = F` (writing to Vx would overwrite the flag you just set), and it often breaks when `y = F` (the operation must still work even after VF is set). The robust approach is: compute the flag into a temporary, compute the arithmetic/logic result, write the result to Vx, and only then write the temporary to VF. This guarantees correct behavior and avoids any x/y/F conflicts.

An example `8xy4` in C, based on this temporary variable approach might look like this:
```c
// Addition
void op_8xy4(uint8_t x, uint8_t y, uint8_t V[16]) {
    // Compute everything first, before touching Vx or VF.
    uint16_t sum   = V[x] + V[y];
    uint8_t  carry = (sum > 0xFF) ? 1 : 0;
    V[x] = sum;
    V[0xF] = carry;
}
```

Another approach would be to put `Vx` and `Vy` into temps and then be safe to use them:

```c
// Subtraction
void op_8xy5(uint8_t x, uint8_t y, uint8_t V[16]) {
    // Save Vx and Vy first, before touching Vx or VF.
    uint8_t vx = V[x];
    uint8_t vy = V[y];
    V[x] = vx - vy;
    V[0xF] = vx >= vy ? 1 : 0;
}
```

Both approaches can be adapted to any of the 8xy4 to 8xyE opcodes.

# General Issues

The reference recommends to not use `VF` otherwise, which is a nice recommendation for game devs, but a bit misleading one for interpreter devs as some games do use it, and it enhances the risk of getting the math opcodes wrong as one assumes the conflict would not happen.

Same goes for the part saying that opcodes should start at even addresses, which rarely is true for 90s programs that often have an id string after a jump and so often continue at an odd address, and is not even valid for 70s ones, there are a bunch that jump to odd addresses, CHIP-8 simply doesn’t care.

# Fx0A

It’s incorrect that Fx0A waits for a key to be pressed, it waits for one to be released, and there are games breaking by ignoring this, especially when using multiple Fx0A back to back, as they trigger all together (there are a few that would e.g. skip the `GAME OVER` screen because of that).

# Mixture of Variants

It refers to what it describes as "standard CHIP-8" and points out that CHIP-48/SuperChip is a todo, but the behavior of 8xy6/8xyE described is the one of CHIP-48/SuperChip, not regular CHIP-8.

It doesn’t describe other quirks like resetting VF to 0 on 8xy1-8xy3, or the increment of I on Fx55/Fx65 either, so fits CHIP-48/SuperChip in that regard, but the Bnnn described is of classic CHIP-8 not CHIP-48/SuperChip, so it invented a mixture of them.

# Dxyn

The reference claims that `Dxyn` wraps sprites that extend past the right or bottom edge (“_if the sprite is positioned so part of it is outside the coordinates of the display, it wraps around to the opposite side of the screen_”). That’s not how classic CHIP-8, CHIP-48, or SuperChip behave. On these machines, pixels that would land outside the display are clipped—they are simply not drawn. Treating them as wrapping causes visual glitches and gameplay bugs in original programs.

What is wrapped is only the starting position. The draw origin (`Vx`, `Vy`) is taken modulo the display size, and then the sprite is drawn from there. After that, any sprite pixels that would cross the display boundary are clipped rather than wrapped. In other words: wrap the origin, don’t wrap the scanlines.

There are variants that deliberately support wraparound drawing. XO-CHIP and the Mega8 mode of some MegaChip implementations allow sprite pixels to wrap across edges during the drawing. Emulators should make this behavior quirk-dependent or variant dependent.


# Masking of Lower Nibble

It would be nice to mention for Ex9E, ExA1 and Fx29 that the value from Vx must be masked with 0xF as only its lower four bits are used for the opcode and programs exist that fail without it (or crash the interpreter) and all three CHIP-8, CHIP-48 and SuperChip only use the lower for bits, and it’s mentioned in the original CHIP-8 documentation from the COSMAC VIP (there it strangely is named "LSD" - "Least Significant Digit").

