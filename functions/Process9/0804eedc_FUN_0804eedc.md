# `FUN_0804eedc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804eedc` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0804eedc_FUN_0804eedc.c`](../../../src/Process9/c/0804eedc_FUN_0804eedc.c) |

## Signature

```c
void FUN_0804eedc(int param_1,int param_2);
```

## Callers

- `0805d006 FUN_0805d006`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0804eedc(int param_1,int param_2)

{
  if (param_2 != 0) {
    *(uint *)(param_1 + 8) = *(uint *)(param_1 + 8) | 0x80000000;
    return;
  }
  *(uint *)(param_1 + 8) = *(uint *)(param_1 + 8) & 0x7fffffff;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
