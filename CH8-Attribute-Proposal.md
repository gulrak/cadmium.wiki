# CH8 Attribute Header, Cheat Sheet

Format version 0: Offsets are  from the first program byte. `S` is the load
address (`0x200`, `0x300` for CHIP-8X, `0x600` for ETI-660).

## Layout

```
Offset  Code      Note
------  --------  -----------------------------------
  +0    1n nn     jump, target nnn, behind attributes
  +2    B0        tag B, version 0
  +3    43 48 38  "CH8"
  +6    L         number of attribute bytes
  +7    VARIANT   always present
  +8    IPF       if L >= 2
  +9    QUIRKS    if L >= 3
 +10    DISPLAY   if L >= 4
 +11    ...       unknown fields, skip
```

## Detection

A header is present only if all of these are true for a file of `n` bytes.
Otherwise the emulator ignores every byte of it.

```
n >= 7  &&  (b[0] & 0xF0) == 0x10  &&  b[2] == 0xB0  &&  b[3..5] == "CH8"
L = b[6]:  L >= 1  &&  n >= 7 + L  &&  ((b[0] & 0x0F) << 8 | b[1]) >= S + 7 + L
```

`B1`–`BF` are unknown versions, so they count as no header.

## Fields

An absent field means the variant defaults. A present `QUIRKS` or
`DISPLAY` byte is absolute: a 0 bit turns the behavior off. Emulators
ignore reserved bits and values.

**VARIANT**

| ID | Variant | ID | Variant |
|---|---|---|---|
| `00` | not specified | `0A` | CHIP-8E |
| `01` | CHIP-8 (COSMAC VIP) | `0B` | CHIP-10 |
| `02` | SUPER-CHIP 1.1 (HP-48) | `0C` | HI-RES CHIP-8 two-page |
| `03` | SUPER-CHIP, modern | `0D` | HI-RES CHIP-8 four-page |
| `04` | XO-CHIP | `0E` | SCHPC / GCHPC |
| `05` | MegaChip | `0F` | DREAM 6800 (CHIPOS) |
| `06` | CHIP-48 | `10` | Hybrid VIP (1802 code) |
| `07` | SUPER-CHIP 1.0 | `11` | Hybrid ETI-660 (1802 code) |
| `08` | ETI-660 | `12` | Hybrid DREAM 6800 (6800 code) |
| `09` | CHIP-8X | `13`–`FF` | reserved |

**IPF** `NE`: IPF = N × 10^E, so `F0` = 15, `21` = 20, `13` = 1000.
`00` means no hint, and the reserved codes `01`–`0F` count as no hint.
Cap the value at what the host can do.

**QUIRKS**

| Mask | Name | When set |
|---|---|---|
| `01` | logic | `8xy1/2/3` set VF to 0 |
| `02` | memoryIncrementByX | `Fx55/Fx65` do I += X |
| `04` | memoryLeaveIUnchanged | `Fx55/Fx65` leave I unchanged |
| `08` | shift | `8xy6/8xyE` shift Vx, ignore Vy |
| `10` | jump | `Bxnn` jumps to xnn + Vx |
| `20` | wrap | sprites wrap instead of clipping at the edge |
| `40` | vblank | `Dxyn` waits for the display interrupt |
| `80` | reserved | |

If neither `02` nor `04` is set, I += X + 1.

**DISPLAY** (only for variants with hires, ignored otherwise)

| Mask | When set |
|---|---|
| `03` | lores `Dxy0`: `00` as the variant does it, `01` 8×16, `02` 16×16, `03` reserved |
| `04` | SC 1.1 collision: hires VF = rows that collided or were clipped at the bottom |
| `08` | lores scrolls by half a lores pixel |
| `10` | `00FE`/`00FF` clear the display |
| `20` | HP-48 style lores drawing (doubled pixels in the hires buffer) |
| `C0` | reserved |

**Defaults for absent fields**

| Variant | QUIRKS | DISPLAY |
|---|---|---|
| `01` CHIP-8 | `41` | not applicable |
| `02` SUPER-CHIP 1.1 | `5C` (vblank only in lores) | `2D` |
| `03` SUPER-CHIP, modern | `1C` | `12` |
| `04` XO-CHIP | `20` | `12` |
| `05`+ | the emulator's own configuration | |

## Using it

- A user setting beats the header. The implementation decides whether a
  database match beats it.
- For an unsupported variant, tell the user and optionally run the closest
  configuration.
- Emulations of the original interpreter use only `VARIANT` and ignore the
  quirk fields.
- Optional: Show which settings came from the header.

## Parser

```c
typedef struct { int present, hasQuirks, hasDisplay; uint8_t variant, ipfCode, quirks, display; } Ch8Attributes;

Ch8Attributes ch8ParseAttributes(const uint8_t* b, size_t n, uint32_t s)
{
    Ch8Attributes a = {0};
    if (n < 7 || (b[0] & 0xF0) != 0x10 || b[2] != 0xB0 || b[3] != 'C' || b[4] != 'H' || b[5] != '8')
        return a;
    size_t l = b[6];
    if (l < 1 || n < 7 + l || (((uint32_t)(b[0] & 0x0F) << 8) | b[1]) < s + 7 + l)
        return a;
    a.present = 1;
    a.variant = b[7];
    if (l >= 2) a.ipfCode = b[8];
    if (l >= 3) a.hasQuirks = 1, a.quirks = b[9] & 0x7F;
    if (l >= 4) a.hasDisplay = 1, a.display = b[10] & 0x3F;
    return a;
}

uint64_t ch8DecodeIpf(uint8_t c)  /* 0 = no hint */
{
    uint64_t ipf = c >> 4;
    for (int e = c & 0x0F; e > 0; --e) ipf *= 10;
    return ipf;
}
```

## Examples

```
12 0A  B0 43 48 38  02  04 13  00          XO-CHIP, IPF 1000, padding
12 0A  B0 43 48 38  03  01 F0 41           CHIP-8, IPF 15, logic + vblank
12 0C  B0 43 48 38  04  03 25 1C 12  00    SCHIP modern, IPF 200000, all
16 0A  B0 43 48 38  02  08 C1  00          ETI-660 at 0x600, IPF 120
```
