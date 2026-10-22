# `SetProcessResourceLimits`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `001038a4` |
| Size | `0x10c` bytes |
| Kind | regular |
| Source | [`001038a4_SetProcessResourceLimits.c`](../../../src/pm/c/001038a4_SetProcessResourceLimits.c) |

## Signature

```c
uint nn::svc::SetProcessResourceLimits(int param_1,int param_2,int param_3,int param_4);
```

## Callers

- `00102054 SetResourceLimitValues`

## Callees

- `00103cac FUN_00103cac`
- `00103ab8 FUN_00103ab8`
- `00102d7c FUN_00102d7c`
- `00103c64 FUN_00103c64`
- `00103c10 FUN_00103c10`

## Supervisor calls

- `svc 0x77`
- `svc 0x5`
- `svc 0x7`

## Decompiled body

```c
uint nn::svc::SetProcessResourceLimits(int param_1,int param_2,int param_3,int param_4)

{
  uint uVar1;
  undefined4 **ppuVar2;
  undefined4 *local_30;
  int iStack_2c;
  undefined4 local_28;
  undefined4 uStack_24;
  undefined1 local_20;
  
  local_28 = *(undefined4 *)(param_4 + 0x200);
  uStack_24 = *(undefined4 *)(param_4 + 0x204);
  iStack_2c = param_4 + 0x230;
  local_20 = *(undefined1 *)(param_3 + 8);
  local_30 = &local_28;
  uVar1 = FUN_00103c10(param_1 + 4,*(undefined4 *)(param_2 + 0xc),*(undefined4 *)(param_2 + 0x18),
                       *(undefined4 *)(param_2 + 0x1c));
  if ((int)uVar1 < 0) {
    return uVar1;
  }
  uVar1 = FUN_00102d7c(param_4 + 0x250,0x22);
  uVar1 = FUN_00103cac(*(undefined4 *)(param_2 + 0xc),param_4 + 0x250,(uVar1 & 0x1fffffff) << 1);
  if ((int)uVar1 < 0) goto LAB_00103998;
  if (*(byte *)(param_4 + 0x36f) < 4) {
    uVar1 = *(uint *)(param_2 + 8);
    software_interrupt(SetProcessResourceLimits);
    ppuVar2 = (undefined4 **)*(undefined1 **)(param_1 + (uint)*(byte *)(param_4 + 0x36f) * 4 + 0x20)
    ;
    if (-1 < (int)uVar1) goto LAB_00103948;
  }
  else {
LAB_00103948:
    local_30 = (undefined4 *)
               CONCAT31(local_30._1_3_,(byte)(((uint)*(byte *)(param_4 + 0x20e) << 0x1c) >> 0x1e));
    uVar1 = *(uint *)(param_2 + 8);
    software_interrupt(SetProcessAffinityMask);
    ppuVar2 = &local_30;
    if (-1 < (int)uVar1) {
      uVar1 = *(uint *)(param_2 + 8);
      software_interrupt(SetProcessIdealProcessor);
      ppuVar2 = (undefined4 **)(uVar1 & 0x80000000);
      if (-1 < (int)ppuVar2) {
        return uVar1;
      }
    }
  }
  FUN_00103c64(*(undefined4 *)(param_2 + 0xc),ppuVar2);
LAB_00103998:
  FUN_00103ab8(param_1 + 4,*(undefined4 *)(param_2 + 0xc));
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
