# High-Level Cycle Accurate HP-48SX SuperCHIP 1.1

_(Version 1.0, 2026-11-06, by Steffen "Gulrak" Schümann)_

This document describes the opcode execution timing of the SCHIP 1.1 interpreter as it runs on an
HP-48SX, in the same style as the [VIP CHIP-8 timing](https://github.com/gulrak/cadmium/wiki/VIP-CHIP-8-Timing)
page. With it, a high level CHIP-8 interpreter can start every opcode at the same machine cycle as
SCHIP 1.1 does on the calculator, and decrement the timers at the same opcode boundaries.

The timing was researched on my HP-48SX emulation core, running a Rev E ROM and the original SCHIP-1.1
interpreter binary. For each instruction in the test rows, the start cycle count was recorded at the
start, the dispatch and hardware timer reads. The values were then fitted against the results of these
measurements over a corpus of programs and run in comparative runs to verify the model and discover
the variable parts. As verification, the strict version was replayed against the logged measurements:
for 90,160 instructions from test programs (covering every opcode with random operands, sprites,
collisions, scrolling, keys and sound) and 530,829 instructions from 14 SuperChip games the model
replicates the start cycle of every instruction and every 64 Hz timer tick exactly.

_**Disclaimer:** The cycle unit is that of Cadmium's Saturn model. How exactly that model matches a
real HP-48SX is a separate question, I tried hard to make my HP Saturn L2 as accurate as I could, but
existing documentation is sparse and disagreeing with each other in some details, this page can only
be as good as that model. Also, a few memory accesses of the interpreter read or write an odd number
of nibbles, and the Saturn needs one cycle more when such access starts at an odd address. The
numbers here are for the memory layout Cadmium ends up with; on a real calculator with other objects
in memory, single opcodes can differ by a cycle or two, but for complete functions on average that
equals out mostly._

## Clock and Timer

All numbers are Saturn clock cycles. The interpreter has no frame concept, all timing is based on the
free running hardware timer TIMER2, which counts down at 8192 Hz. Cadmium advances it every 199
cycles, so the CPU runs at 199 × 8192 = 1,630,208 cycles per second.

SCHIP decrements the delay/sound timers at 64 Hz, every 128 TIMER2 counts, which is every  **25472 cycles**.
The interpreter has the interrupts disabled and the LCD controller reads the display memory on its own,
so no cycle stealing occurs. The display content is visible as soon as it is written on the calculator.

## The Instruction Loop

Every instruction is made of three parts:

1. **Real-time work** (`realtime`): toggle the speaker if the sound timer is running, poll TIMER2 and
   handle a 64 Hz tick if one is due.
2. **Dispatch**: increment the PC, fetch and decode the opcode. This is always **242** cycles.
3. **Execute**: the opcode itself, listed in the table below.

So without a tick and without sound, an opcode takes `169 + 242 + execute` cycles. The cheapest opcodes,
`1nnn` and `Annn`, take 518 cycles, so SCHIP runs at most about 3150 instructions per second (49 per
64 Hz tick). In the measured games the average was 760 to 2850 instructions per second.

### Real-time work

The cost depends on the timers as they are when the chores start (before a decrement):

```
cost = 169
if soundTimer != 0:
    cost += 103                      // the speaker is toggled
readCycle = startCycle + 79 + (soundTimer != 0 ? 103 : 0)
if readCycle >= nextTickCycle:       // a 64 Hz tick
    nextTickCycle += 25472
    cost += 385 + (delayTimer != 0 ? 12 : 0) + (soundTimer != 0 ? 12 : 0)
    if delayTimer != 0: delayTimer -= 1
    if soundTimer != 0: soundTimer -= 1
```

Some things to note:

- **At most one tick per poll.** The interpreter compares the masked timer with the time of the last
  tick, which it keeps in R1 and moves by one tick each time. If an instruction takes longer than one
  tick (e.g. a scroll, or a sprite draw), the missed ticks are handled one per instruction afterwards.
  Ticks are never lost, but they come late. The model above gives exactly this behaviour, as
  `nextTickCycle` only advances by one tick per poll.
- **Catch-up at the start.** When SCHIP starts, it reads the timer, masks it, and then stores the
  *mask* (`#F80`) instead of the masked value into R1 (the same line is in CHIP-48 and S-CHIP 1.0). So
  the first 0 to 31 polls each find a tick due, depending on the timer value at start, and decrement the
  timers. To emulate it, start with `nextTickCycle` that many ticks in the past, e.g.
  `nextTickCycle = startCycle - pendingTicks * 25472`.
- **Phase.** Where the 64 Hz ticks fall relative to the program start depends on the timer value when
  the program was started, so any phase is as correct as any other.
- **Nibble timing.** The timer is read nibble by nibble, so on the real thing every second tick boundary
  can be seen one or two cycles later than the simple `>=` check above suggests. Tick decisions only
  depend on this when a poll is within two cycles of the boundary.
- **The sound.** The speaker is toggled once per instruction while the sound timer is not zero, so the
  tone frequency depends on how fast the program runs. A `1nnn` loop with sound takes 621 cycles per
  instruction, which gives a square wave of about 1310 Hz.
- **Control keys.** On a tick, the routine also scans the ENTER, backstep (`←`) and `+/-` keys and
  acts on their release: ENTER restarts the program, backstep exits the interpreter, and `+/-` switches
  the sound on or off. These paths were not measured.

## Opcodes

The _Execute_ column is the opcode part only, _Total_ is the sum of real-time chores (169, without
tick and sound), dispatch (242) and execute. `x` is the X nibble of the opcode, `VX` its register.

| Opcode | Execute | Total<br>Cycles | Notes |
|:------:|--------:|----------------:|:------|
| `00Cn` | 16866 - 125 × n | 17277 - 125 × n | _scrolls n LCD rows, that is n/2 lores pixels; `00C0` stops the interpreter with an error_ |
| `00E0` | 11354 | 11765 | |
| `00EE` | 308 | 719 | |
| `00FB` | 15921 | 16332 | |
| `00FC` | 15450 | 15861 | |
| `00FD` | - | - | _exits the interpreter_ |
| `00FE` | 241 | 652 | |
| `00FF` | 214 | 625 | |
| `1nnn` | 107 | 518 | |
| `2nnn` | 296 | 707 | |
| `3xnn` | 148 | 559 | _+41 if skipping_ |
| `4xnn` | 148 | 559 | _+52 if skipping_ |
| `5xy0` | 250 | 661 | _+41 if skipping_ |
| `6xnn` | 132 | 543 | |
| `7xnn` | 152 | 563 | |
| `8xy0` | 284 | 695 | |
| `8xy1` | 315 | 726 | |
| `8xy2` | 336 | 747 | |
| `8xy3` | 375 | 786 | |
| `8xy4` | 481 | 892 | |
| `8xy5` | 514 | 925 | |
| `8xy6` | 518 | 929 | |
| `8xy7` | 574 | 985 | |
| `8xyE` | 561 | 972 | |
| `9xy0` | 250 | 661 | _+52 if skipping_ |
| `Annn` | 107 | 518 | |
| `Bxnn` | 223 | 634 | _jumps to `xnn + VX`_ |
| `Cxnn` | 187 | 598 | |
| `Dxyn` | * | * | _[see below](#dxyn-lores-the-waiting-one)_ |
| `Ex9E` | 397 | 808 | _+52 if skipping_ |
| `ExA1` | 409 | 820 | _+41 if skipping_ |
| `Fx07` | 282 | 693 | |
| `Fx0A` | * | * | _[see below](#fx0a-waiting-for-a-key)_ |
| `Fx15` | 304 | 715 | |
| `Fx18` | 323 | 734 | |
| `Fx1E` | 282 | 693 | _stops the interpreter with an error if `I + VX` exceeds `0xFFF`_ |
| `Fx29` | 308 | 719 | |
| `Fx30` | 345 | 756 | |
| `Fx33` | 614 | 1025 | _+ 55 × (bit length of `VX`) + 26 × (set bits in `VX`)_ |
| `Fx55` | 492 | 903 | _+ 86 × x_ |
| `Fx65` | 511 | 922 | _+ 86 × x_ |
| `Fx75` | 493 | 904 | _+ 77 × min(x, 7)_ |
| `Fx85` | 512 | 923 | _+ 77 × min(x, 7)_ |

Every other `0nnn` and every unknown opcode stops the interpreter with an error, as do a stack
overflow on `2nnn`, a stack underflow on `00EE` and `Fx33` with `I > 0xFFD`.

**The `00nn` chain:** The `0` group compares the opcode against `00E0`, `00EE`, `00FF`, `00FE`, `00FD`,
`00FC`, `00FB` and `00Cn` in this order, which is why opcodes further down the chain have a bit more
overhead.

**`Fx33`:** The conversion loops over the bits of `VX` from the lowest up to the highest set one, and
adds a BCD constant for every set bit. So `0` costs 614, `1` costs 614 + 55 + 26, and `255` costs
614 + 8 × 55 + 8 × 26 = 1262 cycles to execute.

## Dxyn lores: The Waiting One

In lores mode, `Dxyn` waits for the next 64 Hz tick before it draws, by calling the real-time chores in
a loop. This is the only display wait SCHIP 1.1 has. Each of these calls is a full poll as described
above, so the speaker toggling and the timer decrement happen there too.

```
x = VX & 63, y = VY & 31
lines = n == 0 ? 16 : n - max(0, n + y - 32)

cycles += 55                            // after dispatch, up to the wait loop
do:
    tick = realtime()                   // adds its cost, see above
    cycles += 7
while not tick
cycles += 1232
        + lines * (405 + 80 * (8 + (x & 7)))
        + 3 * setBits                   // set bits in the sprite bytes drawn
        + 10 * collidingLines
        - (collidingLines > 0 ? 2 : 0)
        - (x >= 56 ? 38 * lines : 0)    // clipped at the right edge
        + (n != 0 && n + y >= 32 ? 2 : 0)
```

The `80 * (8 + (x & 7))` part is a shift loop, which places each sprite byte at its pixel position
with every pixel doubled. A line collides if one of its pixels hits a set pixel. Only the
part that is visible counts: there is no wrapping, the sprite is clipped at the right edge (x 56 and
above) and the bottom edge.

`Dxy0` in lores draws 16 lines of 8 pixels, one byte each, and is not clipped at the bottom. With
`y > 16` it writes past the display row table, so its effect (and timing) is undefined.

VF is set to 1 if any line collided.

## Dxyn hires

In hires mode there is no wait.

```
x = VX & 127, y = VY & 63
big = n == 0                            // 16x16 sprite
rows = big ? 16 : n
lines = rows - max(0, rows + y - 64)

cycles += 1306
        + (big ? 4 : 0)
        + (rows + y >= 64 ? 2 : 0)
        + lines * (lineCost + 60 * ((big ? 16 : 8) + (x & 3)))
        - 2 * collidingLines
```

`lineCost` depends on how many nibbles of the line are visible at the right edge:

| `x` | 8 pixels wide | 16 pixels wide |
|:---:|:---:|:---:|
| 0 to 111 | 365 | 414 |
| 112 to 115 | 365 | 407 |
| 116 to 119 | 365 | 398 |
| 120 to 123 | 358 | 389 |
| 124 to 127 | 349 | 380 |

Unlike lores mode, the number of set bits does not change the timing here.

VF is set to the number of lines that collided plus the number of lines clipped at the bottom.

## Fx0A: Waiting for a Key

`Fx0A` tests one key per round, cycling through the keys 0 to F, and calls the real-time chores
between the tests. Once a key is found, it sets the sound timer to 4 before every poll until the key
is released. Then it returns at once, so unlike the VIP it doesn't wait for the beep to end.

```
cycles += 374                           // after dispatch: setup and test of key 0
key = 0
while key is not pressed:
    realtime()                          // adds its cost
    cycles += 210                       // key = (key + 1) & 15 and test it
cycles += 113
loop:
    soundTimer = 4
    realtime()
    if key is still pressed:
        cycles += 308
    else:
        break
cycles += 259                           // store the key in VX
```

As key presses come from outside, the exact timing rarely matters, but the structure matters: a key is
only seen when the scan reaches it, and holding a key keeps the sound on.

## Acknowledgements

**Andreas Gustafsson** for CHIP-48 and **Erik Bryntse** for SCHIP, whose 1.0 source made it possible to
reconstruct the 1.1 source the timing here was derived from.

## Changelog

#### 1.0, 2026-11-06
* Initial version
