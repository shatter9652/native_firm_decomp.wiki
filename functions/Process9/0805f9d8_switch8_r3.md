# `switch8_r3`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805f9d8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0805f9d8_switch8_r3.c`](../../../src/Process9/c/0805f9d8_switch8_r3.c) |

## Signature

```c
void switch8_r3(void);
```

## Callers

- `080443f4 FUN_080443f4`
- `0805b354 wrap_switch8_r3_0805b354`
- `08062788 FUN_08062788`
- `08046138 wrap_switch8_r3_08046138`
- `0805f59c FUN_0805f59c`
- `0804a3b8 FUN_0804a3b8`
- `0805a746 wrap_switch8_r3_0805a746`
- `0804c0f4 FUN_0804c0f4`
- `08051600 FUN_08051600`
- `08059400 wrap_switch8_r3_08059400`
- `08058f1c FUN_08058f1c`
- `08058042 FUN_08058042`
- `08063204 FUN_08063204`
- `08076e30 wrap_switch8_r3_08076e30`
- `08033db4 FUN_08033db4`
- `0803fea4 FUN_0803fea4`
- `0806b3ac FUN_0806b3ac`
- `0807b36c wrap_switch8_r3_0807b36c`
- `080459e4 wrap_switch8_r3`
- `0807a25c wrap_switch8_r3_0807a25c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
/* WARNING: This is an inlined function */

void switch8_r3(void)

{
  byte bVar1;
  uint in_r3;
  int unaff_lr;
  
  if (in_r3 < *(byte *)(unaff_lr + -1)) {
    bVar1 = *(byte *)(unaff_lr + in_r3);
  }
  else {
    bVar1 = *(byte *)(unaff_lr + (uint)*(byte *)(unaff_lr + -1));
  }
                    /* WARNING: Could not recover jumptable at 0x0805f9ec. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  (*(code *)(unaff_lr + (uint)bVar1 * 2))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
