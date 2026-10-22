# `TerminateProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `001029d4` |
| Size | `0x1b8` bytes |
| Kind | regular |
| Source | [`001029d4_TerminateProcess.c`](../../../src/pm/c/001029d4_TerminateProcess.c) |

## Signature

```c
uint nn::svc::TerminateProcess(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,uint param_5);
```

## Callers

- `00104ea0 FUN_00104ea0`
- `00103fe0 SetResourceLimitValues`
- `00102524 FUN_00102524`

## Callees

- `00103208 FUN_00103208`
- `00102cb4 FUN_00102cb4`
- `00102cb0 Break`
- `001031b0 FUN_001031b0`
- `00103154 Run`
- `00103288 FUN_00103288`
- `0010167c TerminateProcess`
- `00103414 FUN_00103414`
- `00103178 FUN_00103178`
- `00101cfc FUN_00101cfc`

## Supervisor calls

- `svc 0x76`

## Referenced data

- `00102b8c undefined4`
- `00102b90 undefined4`
- `00102b94 undefined4`
- `00106048 undefined4`
- `00102b98 undefined4`
- `00102b9c undefined4`
- `00102ba0 undefined4`

## Decompiled body

```c
uint nn::svc::TerminateProcess
               (int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,uint param_5)

{
  uint uVar1;
  uint uVar2;
  int iVar3;
  int local_40;
  undefined4 local_3c;
  undefined4 local_38;
  uint local_34;
  int local_30;
  int local_2c;
  int local_28;
  undefined4 uStack_24;
  undefined1 auStack_20 [4];
  int local_1c;
  
  FUN_00103414(auStack_20,param_1 + 0xf);
  if ((param_5 & 0x10000) == 0) {
    param_4 = param_3;
  }
  uVar1 = FUN_00103208(&local_28,param_3,param_4);
  if ((uVar1 & 0x80000000) == 0) {
    uVar1 = FUN_001031b0(local_1c,0,local_28,uStack_24);
    if ((int)uVar1 < 0) {
      FUN_00103178(local_28,uStack_24);
    }
    else if (*(int *)(local_1c + 0x208) == *(int *)(DAT_00102b8c + 0x10)) {
      FUN_00101cfc(*(undefined4 *)(local_1c + 0x200),*(undefined4 *)(local_1c + 0x204),
                   local_1c + 0x250);
      local_30 = local_1c;
      local_34 = param_5;
      local_40 = local_28;
      local_3c = uStack_24;
      local_38 = param_3;
      uVar2 = svc::TerminateProcess(param_1,param_2,&local_2c);
      uVar1 = uVar2;
      if (-1 < (int)uVar2) {
        if ((param_5 & 8) == 0) {
          local_40 = (int)*(char *)(DAT_00102b9c + local_1c);
          local_3c = *(undefined4 *)(local_1c + 0x1c);
          local_38 = 0;
          local_34 = 0;
          local_30 = 0;
          uVar1 = Run(*(undefined4 *)(local_2c + 8),&local_40);
          if (-1 < (int)uVar1) {
            *param_1 = local_2c;
            iVar3 = FUN_00102cb4(0x10c,0);
            if ((iVar3 == DAT_00102ba0) && (iVar3 < 0)) {
              Break(iVar3,0x102b48);
            }
            goto LAB_00102b78;
          }
        }
        else {
          uVar1 = DAT_00102b98;
          if (param_1[0xe] == *DAT_00102b94) {
            param_1[0xe] = *(int *)(local_2c + 8);
            uVar1 = uVar2;
            goto LAB_00102b78;
          }
        }
        software_interrupt(TerminateProcess);
      }
    }
    else {
      FUN_00103178(local_28,uStack_24);
      uVar1 = DAT_00102b90;
    }
  }
LAB_00102b78:
  FUN_00103288(auStack_20);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
