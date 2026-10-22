# `FUN_0804cfac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804cfac` |
| Size | `0x54` bytes |
| Kind | leaf |
| Source | [`0804cfac_FUN_0804cfac.c`](../../../src/Process9/c/0804cfac_FUN_0804cfac.c) |

## Signature

```c
undefined4 FUN_0804cfac(undefined4 param_1);
```

## Callers

- `0808721c FUN_0808721c`
- `080854c8 FUN_080854c8`
- `08086ddc FUN_08086ddc`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `0804cfb8 pointer`

## Decompiled body

```c
undefined4 FUN_0804cfac(undefined4 param_1)

{
  switch(param_1) {
  case 0:
    return 0xd;
  case 1:
    return 0x2d;
  case 2:
    return 0x31;
  case 3:
    return 0x38;
  case 4:
    return 0x32;
  case 5:
  case 9:
    return 0x39;
  case 6:
    return 0x2e;
  default:
    return 0x40;
  case 8:
    return 0x36;
  }
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
