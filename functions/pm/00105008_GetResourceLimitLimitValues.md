# `GetResourceLimitLimitValues`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00105008` |
| Size | `0xe4` bytes |
| Kind | leaf |
| Source | [`00105008_GetResourceLimitLimitValues.c`](../../../src/pm/c/00105008_GetResourceLimitLimitValues.c) |

## Signature

```c
void nn::svc::GetResourceLimitLimitValues(int param_1,uint *param_2,int param_3,int param_4,int param_5,undefined4 param_6,int param_7,int param_8);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x39`

## Referenced data

- `001050ec undefined4`
- `001050f0 undefined4`
- `00106050 undefined4`

## Decompiled body

```c
void nn::svc::GetResourceLimitLimitValues
               (int param_1,uint *param_2,int param_3,int param_4,int param_5,undefined4 param_6,
               int param_7,int param_8)

{
  uint uVar1;
  uint *puVar2;
  uint local_38;
  int iStack_34;
  uint local_30;
  uint uStack_2c;
  uint local_28 [3];
  
  if ((param_4 == 9 && param_5 == 0) && (param_8 == 0 && param_7 == 0)) {
    if (param_3 == 0) {
      software_interrupt(GetResourceLimitLimitValues);
      if ((int)&local_30 < 0) {
        return;
      }
      if ((int)(uint)(local_30 < 5) <= (int)uStack_2c) {
        local_28[0] = 0;
        local_28[1] = 0;
        uVar1 = (uint)*(char *)(param_1 + 0x37);
        local_38 = local_30 - uVar1;
        iStack_34 = uStack_2c - (((int)uVar1 >> 0x1f) + (uint)(local_30 < uVar1));
        puVar2 = local_28;
        if ((int)-(iStack_34 + (uint)(local_38 != 0)) < 0 !=
            (SBORROW4(0,iStack_34) != SBORROW4(-iStack_34,(uint)(local_38 != 0)))) {
          puVar2 = &local_38;
        }
        local_30 = *puVar2;
        uStack_2c = puVar2[1];
      }
    }
    else if (DAT_001050ec < 0) {
      return;
    }
    *param_2 = local_30;
    param_2[1] = uStack_2c;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
