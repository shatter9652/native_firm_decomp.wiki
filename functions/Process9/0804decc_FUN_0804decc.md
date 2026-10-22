# `FUN_0804decc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804decc` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`0804decc_FUN_0804decc.c`](../../../src/Process9/c/0804decc_FUN_0804decc.c) |

## Signature

```c
int FUN_0804decc(uint param_1,uint param_2);
```

## Callers

- `0807f146 FUN_0807f146`

## Callees

- `08061e90 FUN_08061e90`

## Decompiled body

```c
int FUN_0804decc(uint param_1,uint param_2)

{
  undefined8 uVar1;
  
  uVar1 = FUN_08061e90(param_1,param_2);
  return (int)uVar1 + (uint)((int)((ulonglong)uVar1 >> 0x20) != 0);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
