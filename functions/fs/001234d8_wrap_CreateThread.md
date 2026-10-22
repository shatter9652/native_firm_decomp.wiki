# `wrap_CreateThread`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001234d8` |
| Size | `0xe4` bytes |
| Kind | wrapper (single call) |
| Source | [`001234d8_wrap_CreateThread.c`](../../../src/fs/c/001234d8_wrap_CreateThread.c) |

## Signature

```c
int wrap_CreateThread(undefined4 *param_1,int *param_2,undefined4 param_3,undefined4 param_4,int param_5,uint param_6,undefined4 param_7,int param_8);
```

## Callers

- `00122ad0 ref_fs_USER`

## Callees

- `00123dc0 CreateThread`

## Referenced data

- `001235bc undefined4`
- `001235c0 undefined4`
- `001235c4 undefined4`

## Decompiled body

```c
int wrap_CreateThread(undefined4 *param_1,int *param_2,undefined4 param_3,undefined4 param_4,
                     int param_5,uint param_6,undefined4 param_7,int param_8)

{
  uint uVar1;
  int iVar2;
  int *piVar3;
  uint uVar4;
  undefined4 local_28 [2];
  
  uVar4 = param_5 - *param_2 & 0xfffffff8;
  if (param_8 == 0) {
    param_5 = 0;
  }
  (*(code *)param_2[1])(param_4,uVar4);
  piVar3 = (int *)(uVar4 - 0x18);
  *piVar3 = param_2[2];
  uVar1 = param_2[3];
  *(int *)(uVar4 - 8) = param_5;
  *(uint *)(uVar4 - 0xc) = uVar4;
  *(uint *)(uVar4 - 0x14) = uVar1;
  *(undefined4 *)(uVar4 - 0x10) = param_3;
  if (param_6 < 0x21) {
    uVar1 = param_6 + 0x20;
  }
  local_28[0] = 0;
  if (0x20 < param_6) {
    if (DAT_001235bc + param_6 < 0x28) {
      uVar1 = DAT_001235bc + param_6 + 0x18;
    }
    else {
      uVar1 = DAT_001235c0 + param_6;
      if (0x40 < uVar1) {
        uVar1 = 0xffffffff;
      }
    }
  }
  iVar2 = nn::svc::CreateThread(local_28,DAT_001235c4,piVar3,piVar3,uVar1,param_7);
  if (-1 < iVar2) {
    *param_1 = local_28[0];
    *(undefined1 *)(param_1 + 1) = 0;
    iVar2 = 0;
    *(undefined1 *)((int)param_1 + 5) = 0;
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
