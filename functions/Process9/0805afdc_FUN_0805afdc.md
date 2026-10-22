# `FUN_0805afdc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805afdc` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`0805afdc_FUN_0805afdc.c`](../../../src/Process9/c/0805afdc_FUN_0805afdc.c) |

## Signature

```c
void FUN_0805afdc(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7);
```

## Callers

- `0804752c FUN_0804752c`
- `08045b30 FUN_08045b30`
- `080514ee FUN_080514ee`
- `080298bc FUN_080298bc`
- `08045140 FUN_08045140`
- `08028bfc FUN_08028bfc`
- `0805e12c FUN_0805e12c`

## Callees

- `0802eefc FUN_0802eefc`

## Decompiled body

```c
void FUN_0805afdc(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
                 undefined4 param_5,undefined4 param_6,undefined4 param_7)

{
  FUN_0802eefc(*(int **)(param_1 + 4),param_2,*(undefined4 *)(param_1 + 8),
               *(undefined4 *)(param_1 + 0xc),param_3,param_4,param_5,param_6,param_7);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
