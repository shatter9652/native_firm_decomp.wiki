# `FUN_0805ccea`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805ccea` |
| Size | `0x32` bytes |
| Kind | leaf |
| Source | [`0805ccea_FUN_0805ccea.c`](../../../src/Process9/c/0805ccea_FUN_0805ccea.c) |

## Signature

```c
void FUN_0805ccea(undefined4 *param_1);
```

## Callers

- `080562e2 FUN_080562e2`
- `0806f708 FUN_0806f708`
- `0805a874 FUN_0805a874`
- `08056944 FUN_08056944`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0805ccea(undefined4 *param_1)

{
  *param_1 = 0;
  param_1[1] = 0;
  param_1[3] = 0;
  param_1[2] = 0;
  param_1[5] = 0;
  param_1[4] = 0;
  param_1[7] = 0;
  param_1[6] = 0xffffffff;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
