# `wrap_TerminateProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00104de8` |
| Size | `0x94` bytes |
| Kind | wrapper (single call) |
| Source | [`00104de8_wrap_TerminateProcess.c`](../../../src/pm/c/00104de8_wrap_TerminateProcess.c) |

## Signature

```c
void wrap_TerminateProcess(uint param_1,int param_2,uint param_3,int param_4);
```

## Callers

- `00104148 FUN_00104148`

## Callees

- `00102764 TerminateProcess`

## Supervisor calls

- `svc 0x28`

## Referenced data

- `00104e7c undefined4`

## Decompiled body

```c
void wrap_TerminateProcess(uint param_1,int param_2,uint param_3,int param_4)

{
  longlong lVar1;
  undefined4 uVar2;
  uint uVar3;
  undefined8 *puVar4;
  undefined8 local_30;
  undefined4 local_28;
  undefined4 uStack_24;
  
  software_interrupt(GetSystemTick);
  uVar3 = param_4 - (param_2 + (uint)(param_3 < param_1));
  lVar1 = (ulonglong)(param_3 - param_1) * 3 +
          ((ulonglong)
           (((int)uVar3 >> 0x1f) * DAT_00104e7c +
           (int)((ulonglong)DAT_00104e7c * (ulonglong)uVar3 >> 0x20)) << 0x20 |
          (ulonglong)DAT_00104e7c * (ulonglong)uVar3 & 0xffffffff) +
          CONCAT44(uVar3 * 3,(int)((ulonglong)DAT_00104e7c * (ulonglong)(param_3 - param_1) >> 0x20)
                  );
  local_30 = lVar1;
  lVar1 = local_30;
  local_28 = 0;
  uStack_24 = 0;
  local_30._4_4_ = (undefined4)((ulonglong)lVar1 >> 0x20);
  uVar2 = local_30._4_4_;
  puVar4 = &local_30;
  if (lVar1 < 0) {
    puVar4 = (undefined8 *)&local_28;
  }
  local_30 = lVar1;
  nn::svc::TerminateProcess(param_1,uVar2,*(undefined4 *)puVar4,*(undefined4 *)((int)puVar4 + 4));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
