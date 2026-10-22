# `wrap_ArbitrateAddress_00102104`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00102104` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`00102104_wrap_ArbitrateAddress_00102104.c`](../../../src/sm/c/00102104_wrap_ArbitrateAddress_00102104.c) |

## Signature

```c
void wrap_ArbitrateAddress_00102104(int param_1);
```

## Callers

- `001036a8 FUN_001036a8`
- `00103448 FUN_00103448`
- `00103318 FUN_00103318`
- `00102aa8 FUN_00102aa8`
- `00102dfc FUN_00102dfc`
- `001034d8 FUN_001034d8`
- `00102b78 FUN_00102b78`
- `00102900 FUN_00102900`
- `00103238 FUN_00103238`
- `0010189c FUN_0010189c`
- `00102fb0 FUN_00102fb0`
- `00103090 FUN_00103090`
- `00104100 FUN_00104100`
- `001040bc FUN_001040bc`
- `00102eec FUN_00102eec`
- `001035d0 FUN_001035d0`
- `00102a1c FUN_00102a1c`
- `00102280 FUN_00102280`
- `00102cdc FUN_00102cdc`
- `001037c8 FUN_001037c8`

## Callees

- `00101338 wrap_ArbitrateAddress`

## Decompiled body

```c
void wrap_ArbitrateAddress_00102104(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  iVar1 = coproc_movefrom_User_R_Thread_and_Process_ID();
  if (iVar1 != *(int *)(param_1 + 4)) {
    wrap_ArbitrateAddress(param_1);
    uVar2 = coproc_movefrom_User_R_Thread_and_Process_ID();
    *(undefined4 *)(param_1 + 4) = uVar2;
  }
  *(int *)(param_1 + 8) = *(int *)(param_1 + 8) + 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
