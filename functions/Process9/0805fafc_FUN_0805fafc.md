# `FUN_0805fafc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805fafc` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`0805fafc_FUN_0805fafc.c`](../../../src/Process9/c/0805fafc_FUN_0805fafc.c) |

## Signature

```c
void FUN_0805fafc(int *param_1,uint *param_2);
```

## Callers

- `0807523c FUN_0807523c`
- `0805fb40 ref_disabled`
- `08029efc ref_fixdata`
- `080335e0 FUN_080335e0`
- `080754d0 ref_disabled_080754d0`
- `080753a4 FUN_080753a4`

## Callees

- `0805fdf8 FUN_0805fdf8`

## Referenced data

- `0805fb08 undefined4`

## Decompiled body

```c
void FUN_0805fafc(int *param_1,uint *param_2)

{
  FUN_0805fdf8(param_1,param_2,DAT_0805fb08);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
