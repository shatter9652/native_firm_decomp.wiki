# `TerminateProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `001032d4` |
| Size | `0x13c` bytes |
| Kind | regular |
| Source | [`001032d4_TerminateProcess.c`](../../../src/pm/c/001032d4_TerminateProcess.c) |

## Signature

```c
uint nn::svc::TerminateProcess(undefined4 param_1,int *param_2,int param_3,int param_4,uint param_5);
```

## Callers

- `00102524 FUN_00102524`
- `0010167c TerminateProcess`
- `001009b8 FUN_001009b8`

## Callees

- `00103208 FUN_00103208`
- `001031b0 FUN_001031b0`
- `00103154 Run`
- `0010167c TerminateProcess`
- `00102054 SetResourceLimitValues`
- `00103178 FUN_00103178`
- `00101cfc FUN_00101cfc`

## Supervisor calls

- `svc 0x76`

## Referenced data

- `00103410 undefined4`

## Decompiled body

```c
uint nn::svc::TerminateProcess(undefined4 param_1,int *param_2,int param_3,int param_4,uint param_5)

{
  uint uVar1;
  int local_40;
  uint local_3c;
  int local_38;
  uint local_34;
  int local_30;
  int local_2c;
  int local_28;
  undefined4 uStack_24;
  
  uVar1 = FUN_00103208(&local_28,param_4);
  if (-1 < (int)(uVar1 & 0x80000000)) {
    uVar1 = FUN_001031b0(param_3,uVar1 & 0x80000000,local_28,uStack_24);
    if ((int)uVar1 < 0) {
      FUN_00103178(local_28,uStack_24);
    }
    else {
      FUN_00101cfc(*(undefined4 *)(param_3 + 0x200),*(undefined4 *)(param_3 + 0x204),param_3 + 0x250
                  );
      if ((param_5 & 2) == 0) {
        local_3c = param_5;
        local_40 = param_4;
        local_38 = param_3;
        uVar1 = SetResourceLimitValues(param_1,&local_2c,local_28,uStack_24);
      }
      else {
        local_34 = param_5;
        local_40 = local_28;
        local_3c = uStack_24;
        local_38 = param_4;
        local_30 = param_3;
        uVar1 = svc::TerminateProcess(param_1,0,&local_2c);
      }
      if (-1 < (int)uVar1) {
        local_40 = (int)*(char *)(DAT_00103410 + param_3);
        local_3c = *(undefined4 *)(param_3 + 0x1c);
        local_38 = 0;
        local_34 = 0;
        local_30 = 0;
        uVar1 = Run(*(undefined4 *)(local_2c + 8),&local_40);
        if (-1 < (int)uVar1) {
          if (param_2 != (int *)0x0) {
            *param_2 = local_2c;
          }
          return uVar1;
        }
        software_interrupt(TerminateProcess);
        return uVar1;
      }
    }
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
