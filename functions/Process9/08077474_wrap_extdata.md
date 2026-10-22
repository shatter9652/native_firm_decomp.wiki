# `wrap_extdata`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08077474` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`08077474_wrap_extdata.c`](../../../src/Process9/c/08077474_wrap_extdata.c) |

## Signature

```c
void wrap_extdata(undefined4 *param_1,undefined1 *param_2);
```

## Callers

- `08077454 FUN_08077454`
- `0808771c FUN_0808771c`

## Callees

- `0805f8a0 ref_extdata`

## Referenced data

- `08077488 undefined4`

## Decompiled body

```c
void wrap_extdata(undefined4 *param_1,undefined1 *param_2)

{
  ref_extdata(param_1,DAT_08077488,param_2,0,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
