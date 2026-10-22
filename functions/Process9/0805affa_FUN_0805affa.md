# `FUN_0805affa`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805affa` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`0805affa_FUN_0805affa.c`](../../../src/Process9/c/0805affa_FUN_0805affa.c) |

## Signature

```c
void FUN_0805affa(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `08051c20 FUN_08051c20`
- `08049114 FUN_08049114`
- `080521c0 FUN_080521c0`
- `0808433a FUN_0808433a`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0805affa(undefined4 *param_1,undefined4 param_2)

{
  param_1[2] = 0xc;
  *param_1 = 2;
  param_1[1] = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
