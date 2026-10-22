# `FUN_0803affc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803affc` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`0803affc_FUN_0803affc.c`](../../../src/Process9/c/0803affc_FUN_0803affc.c) |

## Signature

```c
void FUN_0803affc(byte *param_1,int param_2,undefined4 param_3);
```

## Callers

- `0804400c ref_exe_016llx_firm`

## Callees

- `0803b01c FUN_0803b01c`

## Decompiled body

```c
void FUN_0803affc(byte *param_1,int param_2,undefined4 param_3)

{
  FUN_0803b01c((short *)0x0,param_1,param_2,param_3);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
