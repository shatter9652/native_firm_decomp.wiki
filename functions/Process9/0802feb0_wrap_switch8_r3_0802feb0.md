# `wrap_switch8_r3_0802feb0`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802feb0` |
| Size | `0x7a` bytes |
| Kind | wrapper (single call) |
| Source | [`0802feb0_wrap_switch8_r3_0802feb0.c`](../../../src/Process9/c/0802feb0_wrap_switch8_r3_0802feb0.c) |

## Signature

```c
int wrap_switch8_r3_0802feb0(uint *param_1,int param_2,uint param_3,uint param_4,int *param_5);
```

## Callers

- `0802e7f8 wrap_switch8_r3_0802feb0_0802e7f8`
- `0802e818 wrap_switch8_r3_0802feb0_0802e818`

## Callees

- `0805a746 wrap_switch8_r3_0805a746`

## Decompiled body

```c
int wrap_switch8_r3_0802feb0(uint *param_1,int param_2,uint param_3,uint param_4,int *param_5)

{
  int iVar1;
  int iVar2;
  uint *puVar3;
  int local_30;
  uint local_2c;
  uint *puStack_24;
  int iStack_20;
  uint local_1c;
  uint local_18;
  
  iVar1 = 0;
  iVar2 = 0;
  if (((param_1 == (uint *)0x0) || (param_2 == 0)) || (param_5 == (int *)0x0)) {
LAB_0802fedc:
    iVar1 = -2;
  }
  else {
    local_2c = param_3 | param_4;
    if (local_2c != 0) {
      iVar2 = *param_5;
    }
    puVar3 = (uint *)((int)param_1 + param_2);
    *param_5 = 0;
    puStack_24 = param_1;
    iStack_20 = param_2;
    local_1c = param_3;
    local_18 = param_4;
    while ((param_1 < puVar3 && (iVar1 = wrap_switch8_r3_0805a746(param_1,&local_30), iVar1 == 0)))
    {
      if ((local_2c != 0) && (*param_5 == iVar2)) goto LAB_0802fedc;
      if (local_1c != 0) {
        *(uint **)(local_1c + *param_5 * 4) = param_1;
      }
      if (local_18 != 0) {
        *(int *)(local_18 + *param_5 * 4) = local_30;
      }
      *param_5 = *param_5 + 1;
      param_1 = (uint *)((int)param_1 + local_30);
    }
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
