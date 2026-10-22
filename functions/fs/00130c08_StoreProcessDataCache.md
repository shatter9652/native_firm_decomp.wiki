# `StoreProcessDataCache`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00130c08` |
| Size | `0xec` bytes |
| Kind | regular |
| Source | [`00130c08_StoreProcessDataCache.c`](../../../src/fs/c/00130c08_StoreProcessDataCache.c) |

## Signature

```c
void nn::svc::StoreProcessDataCache(int param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `00130d00 FUN_00130d00`

## Callees

- `001263f0 StopDma`
- `00126334 wrap_Break_00126334`
- `0012642c FUN_0012642c`
- `00126364 FUN_00126364`

## Supervisor calls

- `svc 0x53`
- `svc 0x23`

## Referenced data

- `00130cf4 undefined4`
- `00134264 undefined4`
- `00130cf8 undefined4`
- `00130cfc undefined4`

## Decompiled body

```c
void nn::svc::StoreProcessDataCache(int param_1,undefined4 param_2,undefined4 param_3)

{
  uint *puVar1;
  undefined4 uVar2;
  int iVar3;
  int local_34;
  undefined1 local_30;
  undefined1 local_2f;
  undefined1 local_2e;
  undefined1 local_22;
  undefined1 local_21;
  undefined2 local_20;
  undefined2 local_1e;
  undefined2 local_1c;
  undefined2 local_1a;
  
  local_30 = 0xff;
  local_2f = 0;
  local_34 = 0;
  local_2e = 6;
  local_1c = 0x40;
  local_20 = 0x40;
  local_1a = 0x40;
  local_1e = 0x40;
  local_22 = 0xb;
  local_21 = 4;
  uVar2 = *DAT_00130cf4;
  software_interrupt(StoreProcessDataCache);
  FUN_00126364(&local_34,DAT_00130cf8,param_2,param_3,&local_30);
  do {
    iVar3 = FUN_0012642c(&local_34);
    puVar1 = DAT_00130cfc;
  } while (iVar3 == 0);
  *DAT_00130cfc = param_1 << 4 | 0xc;
  wrap_Break_00126334(&local_34);
  *puVar1 = param_1 << 4 | 8;
  StopDma(&local_34);
  StopDma(&local_34);
  if (local_34 != 0) {
    software_interrupt(CloseHandle);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
