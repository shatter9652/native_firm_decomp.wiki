# `FUN_0011dbea`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011dbea` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`0011dbea_FUN_0011dbea.c`](../../../src/fs/c/0011dbea_FUN_0011dbea.c) |

## Signature

```c
undefined4 FUN_0011dbea(int param_1,uint *param_2,uint param_3,int param_4);
```

## Callers

- `0011ddf2 FUN_0011ddf2`
- `001006f6 FUN_001006f6`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_0011dbea(int param_1,uint *param_2,uint param_3,int param_4)

{
  uint uVar1;
  
  uVar1 = (uint)*(ushort *)(param_4 * 2 + param_1 + 0x10);
  if (uVar1 == param_3) {
    return 0;
  }
  *param_2 = uVar1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
