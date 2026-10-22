# `wrap_GetSystemTick_0807cd38`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807cd38` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`0807cd38_wrap_GetSystemTick_0807cd38.c`](../../../src/Process9/c/0807cd38_wrap_GetSystemTick_0807cd38.c) |

## Signature

```c
undefined4 wrap_GetSystemTick_0807cd38(int param_1,undefined4 param_2,uint param_3,int param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `08060984 wrap_GetSystemTick_08060984`

## Decompiled body

```c
undefined4 wrap_GetSystemTick_0807cd38(int param_1,undefined4 param_2,uint param_3,int param_4)

{
  uint uVar1;
  int iVar2;
  bool bVar3;
  uint local_18;
  int local_14;
  
  iVar2 = *(int *)(param_1 + 0xc);
  uVar1 = *(uint *)(param_1 + 8);
  local_18 = param_3;
  local_14 = param_4;
  wrap_GetSystemTick_08060984((undefined8 *)&local_18);
  bVar3 = uVar1 < local_18;
  if ((int)((iVar2 - local_14) - (uint)bVar3) < 0 !=
      (SBORROW4(iVar2,local_14) != SBORROW4(iVar2 - local_14,(uint)bVar3))) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
