# `FUN_0803beea`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803beea` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`0803beea_FUN_0803beea.c`](../../../src/Process9/c/0803beea_FUN_0803beea.c) |

## Signature

```c
void FUN_0803beea(byte *param_1,undefined4 param_2);
```

## Callers

- `0803c8d4 FUN_0803c8d4`

## Callees

- `08050a48 FUN_08050a48`
- `080543a8 FUN_080543a8`

## Decompiled body

```c
void FUN_0803beea(byte *param_1,undefined4 param_2)

{
  FUN_080543a8((uint)*param_1,(short)param_2,(short)((uint)param_2 >> 0x10));
  FUN_08050a48(param_1,0x10,1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
