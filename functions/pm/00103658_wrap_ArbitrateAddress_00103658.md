# `wrap_ArbitrateAddress_00103658`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00103658` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`00103658_wrap_ArbitrateAddress_00103658.c`](../../../src/pm/c/00103658_wrap_ArbitrateAddress_00103658.c) |

## Signature

```c
void wrap_ArbitrateAddress_00103658(int param_1);
```

## Callers

- `00104a90 FUN_00104a90`
- `00102764 TerminateProcess`
- `00103288 FUN_00103288`
- `00100cf4 FUN_00100cf4`
- `001047b0 FUN_001047b0`
- `00103414 FUN_00103414`
- `00100b98 FUN_00100b98`
- `00102054 SetResourceLimitValues`
- `00100a88 FUN_00100a88`
- `00100524 SetResourceLimitValues`
- `001039b0 FUN_001039b0`
- `00102524 FUN_00102524`
- `00104b90 TerminateProcess`
- `0010167c TerminateProcess`
- `00104964 FUN_00104964`
- `0010117c FUN_0010117c`
- `00103ee0 FUN_00103ee0`
- `00104148 FUN_00104148`

## Callees

- `00103ae8 wrap_ArbitrateAddress_00103ae8`

## Decompiled body

```c
void wrap_ArbitrateAddress_00103658(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  iVar1 = coproc_movefrom_User_R_Thread_and_Process_ID();
  if (iVar1 != *(int *)(param_1 + 4)) {
    wrap_ArbitrateAddress_00103ae8(param_1);
    uVar2 = coproc_movefrom_User_R_Thread_and_Process_ID();
    *(undefined4 *)(param_1 + 4) = uVar2;
  }
  *(int *)(param_1 + 8) = *(int *)(param_1 + 8) + 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
