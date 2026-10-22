# `FUN_0802eeec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802eeec` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`0802eeec_FUN_0802eeec.c`](../../../src/Process9/c/0802eeec_FUN_0802eeec.c) |

## Signature

```c
void FUN_0802eeec(uint *param_1,int param_2,undefined4 param_3);
```

## Callers

- `0802b4bc FUN_0802b4bc`
- `0802d0f8 FUN_0802d0f8`

## Callees

- `0805f748 FUN_0805f748`

## Decompiled body

```c
void FUN_0802eeec(uint *param_1,int param_2,undefined4 param_3)

{
  FUN_0805f748(param_1,param_2,param_3,0,0,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
