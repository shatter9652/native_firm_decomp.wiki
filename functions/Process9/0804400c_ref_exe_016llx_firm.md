# `ref_exe_016llx_firm`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804400c` |
| Size | `0xdc` bytes |
| Kind | regular |
| Source | [`0804400c_ref_exe_016llx_firm.c`](../../../src/Process9/c/0804400c_ref_exe_016llx_firm.c) |

## Signature

```c
uint ref_exe_016llx_firm(undefined4 param_1,undefined4 param_2,uint param_3,uint param_4);
```

## Callers

- `08048ca0 FUN_08048ca0`

## Callees

- `0804f188 FUN_0804f188`
- `0803d6f4 FUN_0803d6f4`
- `08044104 FUN_08044104`
- `0803afea FUN_0803afea`
- `0804a4a4 FUN_0804a4a4`
- `080441c4 FUN_080441c4`
- `0803b01c FUN_0803b01c`
- `08056812 FUN_08056812`
- `0803affc FUN_0803affc`
- `08059f4c FUN_08059f4c`

## Referenced strings

```
080440ec "exe:/%016llx/.firm"
```

## Referenced data

- `080440e8 undefined4`
- `08044100 undefined4`

## Decompiled body

```c
uint ref_exe_016llx_firm(undefined4 param_1,undefined4 param_2,uint param_3,uint param_4)

{
  int iVar1;
  int iVar2;
  uint uVar3;
  uint uVar4;
  byte *pbVar5;
  short *psVar6;
  uint local_284 [4];
  uint auStack_274 [8];
  short local_254 [262];
  byte abStack_48 [32];
  undefined4 local_28;
  undefined4 uStack_24;
  uint uStack_20;
  uint uStack_1c;
  
  uVar4 = DAT_080440e8;
  if ((param_3 >> 8 & 0xfffff) == 0) {
    local_284[0] = param_4;
    local_28 = param_1;
    uStack_24 = param_2;
    uStack_20 = param_3;
    uStack_1c = param_4;
    FUN_08056812(abStack_48,0x20,"exe:/%016llx/.firm",param_4);
    FUN_0803d6f4(local_284 + 3);
    local_284[2] = 1;
    pbVar5 = abStack_48;
    psVar6 = local_254;
    local_284[0] = 0;
    local_284[1] = 0;
    FUN_0803afea((int *)local_284);
    while ((iVar1 = FUN_0803affc(pbVar5,0x105,local_284), iVar1 != 0 &&
           (iVar2 = FUN_0803b01c(psVar6,pbVar5,iVar1,local_284), iVar2 != 0))) {
      psVar6 = psVar6 + 1;
      pbVar5 = pbVar5 + iVar1;
    }
    *psVar6 = 0;
    uVar3 = FUN_0804f188(auStack_274,local_254,local_284[2]);
    if (((((uVar3 & 0x3ffff) >> 10 != 0x11) || ((uVar3 & 0x3ff) < 100)) ||
        (uVar4 = DAT_08044100, 0xb3 < (uVar3 & 0x3ff))) &&
       ((uVar4 = uVar3, -1 < (int)uVar3 &&
        (uVar4 = FUN_0804a4a4((int *)(local_284 + 3)), -1 < (int)uVar4)))) {
      iVar1 = FUN_080441c4(local_28,0);
      iVar1 = (iVar1 >> 0x1f) + 1;
      uVar4 = FUN_08044104(local_28,iVar1,(int *)(local_284 + 3));
      if ((-1 < (int)uVar4) &&
         (uVar4 = FUN_08044104(local_28,1 - iVar1,(int *)(local_284 + 3)), -1 < (int)uVar4)) {
        uVar4 = 0;
      }
    }
    FUN_08059f4c((int)(local_284 + 3));
  }
  return uVar4;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
