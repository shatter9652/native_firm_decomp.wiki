# `FUN_0807bbac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807bbac` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`0807bbac_FUN_0807bbac.c`](../../../src/Process9/c/0807bbac_FUN_0807bbac.c) |

## Signature

```c
undefined8 FUN_0807bbac(int param_1);
```

## Callers

- `08064cb8 FUN_08064cb8`
- `08064b58 FUN_08064b58`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined8 FUN_0807bbac(int param_1)

{
  return CONCAT44(*(int *)(param_1 + 0x1c) +
                  (uint)CARRY4(*(uint *)(param_1 + 0x18),*(uint *)(param_1 + 0xc)),
                  *(uint *)(param_1 + 0x18) + *(uint *)(param_1 + 0xc));
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
