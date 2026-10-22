# `FUN_0012fafc`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0012fafc` |
| Size | `0x50` bytes |
| Kind | leaf |
| Source | [`0012fafc_FUN_0012fafc.c`](../../../src/fs/c/0012fafc_FUN_0012fafc.c) |

## Signature

```c
uint FUN_0012fafc(uint *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,int param_7,undefined4 param_8);
```

## Callers

- `001057ac FUN_001057ac`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x32`

## Referenced data

- `0012fb4c undefined4`

## Decompiled body

```c
uint FUN_0012fafc(uint *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
                 undefined4 param_5,undefined4 param_6,int param_7,undefined4 param_8)

{
  uint uVar1;
  int iVar2;
  
  iVar2 = coproc_movefrom_User_R_Thread_and_Process_ID();
  *(undefined4 *)(iVar2 + 0x80) = DAT_0012fb4c;
  *(undefined4 *)(iVar2 + 0x84) = param_2;
  *(undefined4 *)(iVar2 + 0x88) = param_3;
  *(undefined4 *)(iVar2 + 0x8c) = param_4;
  *(undefined4 *)(iVar2 + 0x90) = param_5;
  *(int *)(iVar2 + 0x94) = param_7;
  *(undefined4 *)(iVar2 + 0x98) = param_8;
  *(uint *)(iVar2 + 0x9c) = param_7 << 8 | 6;
  *(undefined4 *)(iVar2 + 0xa0) = param_6;
  uVar1 = *param_1;
  software_interrupt(SendSyncRequest);
  if ((uVar1 & 0x80000000) == 0) {
    uVar1 = *(uint *)(iVar2 + 0x84);
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
