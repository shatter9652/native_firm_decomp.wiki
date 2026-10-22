# `wrap_ControlMemory`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `1400276c` |
| Size | `0x2c` bytes |
| Kind | wrapper (single call) |
| Source | [`1400276c_wrap_ControlMemory.c`](../../../src/loader/c/1400276c_wrap_ControlMemory.c) |

## Signature

```c
void wrap_ControlMemory(undefined4 param_1,undefined4 param_2,int param_3);
```

## Callers

- `140022b8 FUN_140022b8`

## Callees

- `14001960 ControlMemory`

## Decompiled body

```c
void wrap_ControlMemory(undefined4 param_1,undefined4 param_2,int param_3)

{
  undefined1 auStack_8 [4];
  
  nn::svc::ControlMemory(auStack_8,param_2,0,param_3 << 0xc,1,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
