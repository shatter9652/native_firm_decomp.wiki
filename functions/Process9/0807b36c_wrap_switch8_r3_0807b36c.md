# `wrap_switch8_r3_0807b36c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807b36c` |
| Size | `0x30` bytes |
| Kind | wrapper (single call) |
| Source | [`0807b36c_wrap_switch8_r3_0807b36c.c`](../../../src/Process9/c/0807b36c_wrap_switch8_r3_0807b36c.c) |

## Signature

```c
int * wrap_switch8_r3_0807b36c(int *param_1,uint param_2,int param_3);
```

## Callers

- `08052684 FUN_08052684`
- `080527a4 FUN_080527a4`

## Callees

- `0805f9d8 switch8_r3`

## Referenced data

- `0807b374 undefined1`
- `0807b37b undefined1`
- `0807b3a8 undefined4`
- `0807b3ac undefined4`
- `0807b3b0 undefined4`
- `0807b3b4 undefined4`
- `0807b3b8 undefined4`
- `0807b3bc undefined4`

## Decompiled body

```c
/* WARNING: Function: switch8_r3 replaced with injection: switch8_r3 */
/* WARNING (jumptable): Removing unreachable block (ram,0x0807b370) */
/* WARNING: Removing unreachable block (ram,0x0807b370) */

int * wrap_switch8_r3_0807b36c(int *param_1,uint param_2,int param_3)

{
  int *piVar1;
  
                    /* WARNING: Could not recover jumptable at 0x0807b370. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  if (switchdataD_0807b375 <= param_2) {
    param_2 = (uint)switchdataD_0807b375;
  }
  piVar1 = (int *)(*(code *)(&BYTE_0807b375 + (uint)(&BYTE_0807b375)[param_2] * 2))(param_1);
  return piVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
