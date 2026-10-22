# `FUN_0803bdac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803bdac` |
| Size | `0x18` bytes |
| Kind | regular |
| Source | [`0803bdac_FUN_0803bdac.c`](../../../src/Process9/c/0803bdac_FUN_0803bdac.c) |

## Signature

```c
void FUN_0803bdac(byte *param_1);
```

## Callers

- `0803c184 FUN_0803c184`

## Callees

- `080543a8 FUN_080543a8`
- `08052a9c FUN_08052a9c`

## Decompiled body

```c
void FUN_0803bdac(byte *param_1)

{
  FUN_080543a8((uint)*param_1,0,0);
  FUN_08052a9c((uint)*param_1,0x4d);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
