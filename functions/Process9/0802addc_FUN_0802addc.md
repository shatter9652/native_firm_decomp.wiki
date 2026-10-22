# `FUN_0802addc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802addc` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`0802addc_FUN_0802addc.c`](../../../src/Process9/c/0802addc_FUN_0802addc.c) |

## Signature

```c
void FUN_0802addc(void);
```

## Callers

- `0802a220 FUN_0802a220`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `0802adec undefined4`
- `08094db8 undefined1`

## Decompiled body

```c
void FUN_0802addc(void)

{
  if (*DAT_0802adec != '\0') {
    *DAT_0802adec = '\0';
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
