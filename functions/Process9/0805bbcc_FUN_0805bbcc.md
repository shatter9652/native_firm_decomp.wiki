# `FUN_0805bbcc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805bbcc` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`0805bbcc_FUN_0805bbcc.c`](../../../src/Process9/c/0805bbcc_FUN_0805bbcc.c) |

## Signature

```c
void FUN_0805bbcc(undefined4 *param_1);
```

## Callers

- `0804fd30 FUN_0804fd30`
- `08031a40 FUN_08031a40`
- `0805c1f4 FUN_0805c1f4`
- `0805c750 FUN_0805c750`
- `0803f774 FUN_0803f774`
- `0804fde8 FUN_0804fde8`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `0805bbd8 undefined4`

## Decompiled body

```c
void FUN_0805bbcc(undefined4 *param_1)

{
  *param_1 = DAT_0805bbd8;
  param_1[2] = 0;
  param_1[3] = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
