# `FUN_0804ecdc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804ecdc` |
| Size | `0x40` bytes |
| Kind | leaf |
| Source | [`0804ecdc_FUN_0804ecdc.c`](../../../src/Process9/c/0804ecdc_FUN_0804ecdc.c) |

## Signature

```c
undefined4 FUN_0804ecdc(undefined4 param_1,int *param_2);
```

## Callers

- `0804ad78 FUN_0804ad78`
- `0804aec8 FUN_0804aec8`
- `0804ae1c FUN_0804ae1c`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `0804ed1c undefined4`
- `08095250 undefined1`
- `0804ed20 undefined4`
- `0808f614 undefined4`
- `080e3c28 undefined4`

## Decompiled body

```c
undefined4 FUN_0804ecdc(undefined4 param_1,int *param_2)

{
  uint uVar1;
  
  if (((uint)param_2 & -(int)*DAT_0804ed1c) != 0) {
    uVar1 = *(uint *)(*DAT_0804ed20 + 0x2a8);
    *param_2 = (uVar1 << 0x18 | (uVar1 & 0xff00) << 8 | (uVar1 & 0xff0000) >> 8 | uVar1 >> 0x18) +
               0x2a4;
    return 0;
  }
  return 0xfffffffe;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
