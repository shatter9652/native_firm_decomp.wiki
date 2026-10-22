# `wrap_switch8_r3`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080459e4` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`080459e4_wrap_switch8_r3.c`](../../../src/Process9/c/080459e4_wrap_switch8_r3.c) |

## Signature

```c
undefined4 wrap_switch8_r3(int param_1);
```

## Callers

- `080443f4 FUN_080443f4`
- `0804676c FUN_0804676c`

## Callees

- `0805f9d8 switch8_r3`

## Referenced data

- `080459ee undefined1`
- `080459f6 undefined1`

## Decompiled body

```c
/* WARNING: Function: switch8_r3 replaced with injection: switch8_r3 */
/* WARNING (jumptable): Removing unreachable block (ram,0x080459ea) */
/* WARNING: Removing unreachable block (ram,0x080459ea) */

undefined4 wrap_switch8_r3(int param_1)

{
  byte *pbVar1;
  undefined4 uVar2;
  
                    /* WARNING: Could not recover jumptable at 0x080459ea. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  if (param_1 - 7U < (uint)switchdataD_080459ef) {
    pbVar1 = (byte *)(param_1 + 0x80459e8);
  }
  else {
    pbVar1 = &BYTE_080459ef + switchdataD_080459ef;
  }
  uVar2 = (*(code *)(&BYTE_080459ef + (uint)*pbVar1 * 2))();
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
