# `FUN_0802eefc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802eefc` |
| Size | `0x28` bytes |
| Kind | wrapper (single call) |
| Source | [`0802eefc_FUN_0802eefc.c`](../../../src/Process9/c/0802eefc_FUN_0802eefc.c) |

## Signature

```c
void FUN_0802eefc(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7,undefined4 param_8,undefined4 param_9);
```

## Callers

- `0805afdc FUN_0805afdc`

## Callees

- `08030d38 FUN_08030d38`

## Decompiled body

```c
void FUN_0802eefc(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
                 undefined4 param_5,undefined4 param_6,undefined4 param_7,undefined4 param_8,
                 undefined4 param_9)

{
  FUN_08030d38(param_1,param_2,param_3,param_4,param_5,param_6,param_7,param_8,param_9,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
