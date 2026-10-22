# `SetResourceLimitValues`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `001050f4` |
| Size | `0xa0` bytes |
| Kind | leaf |
| Source | [`001050f4_SetResourceLimitValues.c`](../../../src/pm/c/001050f4_SetResourceLimitValues.c) |

## Signature

```c
undefined8 nn::svc::SetResourceLimitValues(int param_1,undefined1 *param_2,int param_3,undefined1 *param_4,int param_5,int param_6);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x79`

## Referenced data

- `00105194 undefined4`
- `00105198 undefined4`
- `00106054 undefined4`

## Decompiled body

```c
undefined8
nn::svc::SetResourceLimitValues
          (int param_1,undefined1 *param_2,int param_3,undefined1 *param_4,int param_5,int param_6)

{
  undefined4 uVar1;
  undefined1 local_10 [4];
  
  uVar1 = DAT_00105194;
  if (((param_3 == 9 && (param_5 == 0 && param_6 == 0)) && (param_2 == (undefined1 *)0x0)) &&
     (param_2 = (undefined1 *)(int)*(char *)(param_1 + 0x36), param_4 <= param_2)) {
    if (param_4 < (undefined1 *)0x5) {
      software_interrupt(SetResourceLimitValues);
      return CONCAT44(local_10,*(undefined4 *)(param_1 + 0x20));
    }
    uVar1 = *(undefined4 *)(param_1 + 0x20);
    param_2 = local_10;
    software_interrupt(SetResourceLimitValues);
  }
  return CONCAT44(param_2,uVar1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
