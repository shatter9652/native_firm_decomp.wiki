# `FUN_0805baca`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805baca` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`0805baca_FUN_0805baca.c`](../../../src/Process9/c/0805baca_FUN_0805baca.c) |

## Signature

```c
void FUN_0805baca(int param_1,undefined2 *param_2);
```

## Callers

- `0803c7e0 FUN_0803c7e0`
- `0807f59c FUN_0807f59c`
- `0807f6e4 FUN_0807f6e4`
- `0805bc30 FUN_0805bc30`

## Callees

- `080605f4 FUN_080605f4`

## Decompiled body

```c
void FUN_0805baca(int param_1,undefined2 *param_2)

{
  undefined2 *puVar1;
  
  puVar1 = (undefined2 *)FUN_080605f4(param_1,0x24);
  *param_2 = *puVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
