# `ref_fs_USER`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00122ad0` |
| Size | `0x5d4` bytes |
| Kind | regular |
| Source | [`00122ad0_ref_fs_USER.c`](../../../src/fs/c/00122ad0_ref_fs_USER.c) |

## Signature

```c
void ref_fs_USER(void);
```

## Callers

- `00100000 ctr_entry`

## Callees

- `00123284 FUN_00123284`
- `001237bc FUN_001237bc`
- `00115904 FUN_00115904`
- `001235d8 FUN_001235d8`
- `0012339c FUN_0012339c`
- `0011dce8 wrap_ArbitrateAddress_0011dce8`
- `00123224 AcceptSession`
- `0011d4e2 FUN_0011d4e2`
- `0012323c GetThreadId`
- `0011e1a8 Break`
- `001234d8 wrap_CreateThread`
- `00115ac0 FUN_00115ac0`
- `0011597c FUN_0011597c`
- `00100194 FUN_00100194`
- `00115b28 FUN_00115b28`
- `0011d9cc wrap_Break`
- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`
- `00115960 FUN_00115960`
- `0011e608 FUN_0011e608`
- `00123254 FUN_00123254`
- `00100048 FUN_00100048`

## Supervisor calls

- `svc 0x18`
- `svc 0x23`

## Referenced strings

```
0013401a "fs:USER"
0013400c "fs:LDR"
00134013 "fs:REG"
```

## Referenced data

- `001230a4 undefined4`
- `00134004 undefined4`
- `001230a8 undefined4`
- `0013600c undefined4`
- `001230ac undefined4`
- `00136244 undefined4`
- `00136248 undefined4`
- `0013624c undefined4`
- `00136250 undefined4`
- `00136254 undefined1`
- `001230b0 undefined4`
- `001230b4 undefined4`
- `00136008 undefined4`
- `001230b8 undefined4`
- `001230bc undefined4`
- `00136258 undefined4`
- `0013625c undefined4`
- `00136260 undefined4`
- `00136264 undefined4`
- `00136268 undefined1`
- `001230c0 undefined4`
- `00136298 undefined4`
- `001363ac undefined4`
- `001230c4 undefined4`
- `001364c8 undefined4`
- `001364cc undefined4`
- `001364c0 undefined4`
- `001364c4 undefined4`
- `00139ede undefined1`
- `00139edd undefined1`
- `001364d0 undefined4`
- ...

## Decompiled body

```c
void ref_fs_USER(void)

{
  undefined4 uVar1;
  undefined4 uVar2;
  int iVar3;
  int *piVar4;
  int iVar5;
  uint uVar6;
  undefined4 *puVar7;
  undefined4 extraout_r1;
  undefined4 uVar8;
  int iVar9;
  uint uVar10;
  int iVar11;
  int iVar12;
  int *piVar13;
  int iVar14;
  undefined8 uVar15;
  int local_38;
  int iStack_34;
  int local_30;
  undefined4 local_2c;
  int local_28;
  undefined4 uStack_24;
  undefined4 uStack_20;
  undefined4 local_1c;
  int local_18;
  uint uStack_14;
  int local_10;
  undefined4 uStack_c;
  undefined1 auStack_8 [4];
  undefined1 auStack_4 [4];
  
  nn::svc::GetThreadId(&local_38,*DAT_001230a4);
  local_38 = FUN_001237bc(0x1b000);
  iStack_34 = local_38 + 0x1b000;
  FUN_00100048(&local_38);
  iVar5 = DAT_001230a8;
  uVar8 = extraout_r1;
  if ((*(uint *)(DAT_001230a8 + 0xc) & 1) == 0) {
    uVar15 = FUN_00115b28(DAT_001230a8 + 0xc);
    puVar7 = DAT_001230ac;
    uVar8 = (int)((ulonglong)uVar15 >> 0x20);
    if ((int)uVar15 != 0) {
      *DAT_001230ac = 0;
      puVar7[1] = 0;
      puVar7[2] = 0;
      puVar7[3] = 0;
      *(undefined1 *)(puVar7 + 4) = 0;
      FUN_00115ac0(puVar7,0x7e000);
      uVar8 = DAT_001230b4;
    }
  }
  if (((*(uint *)(iVar5 + 8) & 1) == 0) &&
     (iVar3 = FUN_00115b28(DAT_001230b8,uVar8), puVar7 = DAT_001230bc, iVar3 != 0)) {
    *DAT_001230bc = 0;
    puVar7[1] = 0;
    puVar7[2] = 0;
    puVar7[3] = 0;
    *(undefined1 *)(puVar7 + 4) = 0;
    FUN_00115ac0(puVar7,0x10000);
  }
  iVar3 = DAT_001230c0;
  iVar11 = *(int *)(DAT_001230c0 + -0x48);
  iVar9 = *(int *)(DAT_001230c0 + -0x34);
  iVar12 = iVar11 + *(int *)(DAT_001230c0 + -0x44);
  iVar14 = iVar9 + *(int *)(DAT_001230c0 + -0x30);
  local_38 = 8;
  FUN_0011597c(DAT_001230c0 + 4,iVar11,iVar12 - iVar11,0x200);
  local_38 = 8;
  FUN_0011597c(iVar3 + 0x118,iVar9,iVar14 - iVar9,0x200);
  uVar10 = DAT_001230c4;
  *(undefined4 *)(iVar3 + 0x234) = 0;
  *(undefined4 *)(iVar3 + 0x238) = 0;
  *(int *)(iVar3 + 0x22c) = iVar9;
  *(int *)(iVar3 + 0x230) = iVar14;
  *(undefined1 *)(uVar10 + iVar3) = 0;
  *(undefined1 *)((uVar10 - 1) + iVar3) = 1;
  *(undefined1 *)((uVar10 | (int)uVar10 >> 0xc) + iVar3) = 0;
  FUN_0011e608(iVar3 + 0x23c);
  *(int *)(iVar3 + 0x3c40) = iVar12 - iVar11;
  *(undefined4 *)(iVar3 + 0x3c44) = 0;
  iVar9 = DAT_001230c0;
  piVar4 = (int *)(DAT_001230c0 + -0x14);
  *(undefined1 *)(iVar3 + 0x3c48) = 0;
  *piVar4 = iVar9;
  *(int *)(iVar9 + -0x10) = iVar9;
  *(int *)(iVar9 + -0xc) = iVar9;
  *(int *)(iVar9 + -8) = iVar9;
  *(int *)(iVar9 + -4) = iVar9;
  if (((*(uint *)(iVar5 + 4) & 1) == 0) &&
     (iVar5 = FUN_00115b28(DAT_001230c8), puVar7 = DAT_001230cc, iVar5 != 0)) {
    *DAT_001230cc = 0;
    puVar7[1] = 0;
    puVar7[2] = 0;
    puVar7[3] = 0;
    *(undefined1 *)(puVar7 + 4) = 0;
    FUN_00115ac0(puVar7,0x20000);
  }
  iVar5 = DAT_001230d0;
  iVar3 = *DAT_001230d4;
  iVar11 = DAT_001230d4[1];
  local_38 = 5;
  FUN_0011597c(DAT_001230d0 + 4,iVar3,(iVar3 + iVar11) - iVar3,0x1000);
  uVar10 = DAT_001230c4;
  *(undefined4 *)(iVar5 + 0x22c) = 0;
  *(undefined4 *)(iVar5 + 0x230) = 0;
  *(undefined4 *)(iVar5 + 0x234) = 0;
  *(undefined4 *)(iVar5 + 0x238) = 0;
  *(undefined1 *)(uVar10 + iVar5) = 0;
  *(undefined1 *)((uVar10 - 1) + iVar5) = 0;
  *(undefined1 *)((uVar10 | (int)uVar10 >> 0xc) + iVar5) = 0;
  FUN_0011e608(iVar5 + 0x23c);
  iVar9 = 0;
  *(int *)(iVar5 + 0x3c40) = (iVar3 + iVar11) - iVar3;
  *(undefined4 *)(iVar5 + 0x3c44) = 0;
  iVar3 = DAT_001230e0;
  *(undefined1 *)(iVar5 + 0x3c48) = 0;
  uVar8 = DAT_001230dc;
  iVar5 = DAT_001230d8;
  puVar7 = DAT_001230a4;
  local_10 = DAT_001230d8 + 0x1a000;
  *(undefined1 *)(iVar3 + DAT_001230d8) = 0;
  *(undefined4 *)(iVar5 + 0x1a054) = *(undefined4 *)(iVar5 + 0x1a038);
  do {
    iVar3 = iVar9 * 4;
    iVar9 = iVar9 + 1;
    *(undefined4 *)(*(int *)(iVar5 + 0x1a258) + iVar3) = puVar7[1];
    uVar2 = DAT_001230ec;
    uVar1 = DAT_001230e8;
  } while (iVar9 < 0x80);
  uVar10 = 0;
  *(undefined4 *)(DAT_001230e4 + iVar5) = 0;
  do {
    local_28 = 8;
    local_1c = uVar2;
    uStack_24 = DAT_001230f4;
    uStack_20 = uVar1;
    local_38 = iVar5 + uVar10 * 0x5000 + 0xb018;
    iStack_34 = uVar8;
    local_30 = 1;
    local_2c = 0;
    local_18 = iVar5;
    uStack_14 = uVar10;
    uVar6 = wrap_CreateThread(iVar5 + uVar10 * 8 + 0x1a018,&local_28,DAT_001230f0,&local_18);
    if ((uVar6 & 0x7e00000) != 0x600000 && (int)uVar6 < 0) {
      wrap_Break();
    }
    uVar10 = uVar10 + 1;
  } while (uVar10 < 4);
  FUN_0011d4e2(&uStack_c,DAT_001230f8,4,3);
  iVar5 = FUN_001235d8();
  if (iVar5 < 0) {
    nn::svc::Break();
  }
  iVar5 = FUN_00123284();
  if (iVar5 < 0) {
    nn::svc::Break();
  }
  uVar8 = DAT_001230fc;
  iVar9 = FUN_00115960();
  iVar5 = DAT_00123100;
  iVar3 = DAT_00123100;
  if (iVar9 != 0) {
    iVar3 = FUN_00115904(&uStack_c,uVar8,7,0x1e);
  }
  if (iVar3 < 0) {
    nn::svc::Break();
  }
  uVar8 = DAT_00123104;
  iVar9 = FUN_00115960();
  iVar3 = iVar5;
  if (iVar9 != 0) {
    iVar3 = FUN_00115904(auStack_8,uVar8,6,2);
  }
  if (iVar3 < 0) {
    nn::svc::Break();
  }
  uVar8 = DAT_00123108;
  iVar3 = FUN_00115960();
  if (iVar3 != 0) {
    iVar5 = FUN_00115904(auStack_4,uVar8,6,2);
  }
  if (iVar5 < 0) {
    nn::svc::Break();
  }
  iVar5 = DAT_001230d8 + 0x1a048;
  piVar4 = (int *)(DAT_001230d8 + 0x1a45c);
  piVar13 = (int *)(DAT_001230d8 + 0x1a038);
  local_2c = DAT_0012310c;
  do {
    while( true ) {
      local_38 = -1;
      iStack_34 = 0xffffffff;
      iVar3 = FUN_00123254(&local_30,&uStack_c,3,0);
      if (iVar3 < 0) {
        nn::svc::Break();
      }
      local_28 = 0;
      iVar3 = nn::svc::AcceptSession(&local_28,(&uStack_c)[local_30]);
      if (iVar3 < 0) {
        nn::svc::Break();
      }
      if (local_30 != 0) break;
      iVar3 = FUN_00100194(0x1d8);
      if (iVar3 != 0) {
        uVar8 = 0;
LAB_00122fc4:
        puVar7 = (undefined4 *)FUN_0012339c(iVar3,uVar8);
        if (puVar7 != (undefined4 *)0x0) goto LAB_00123010;
      }
LAB_00123084:
      software_interrupt(CloseHandle);
      if (local_28 < 0) {
        nn::svc::Break();
      }
    }
    if (local_30 == 1) {
      iVar3 = FUN_00100194(0x1d8);
      if (iVar3 != 0) {
        uVar8 = 1;
        goto LAB_00122fc4;
      }
      goto LAB_00123084;
    }
    if ((local_30 != 2) || (puVar7 = (undefined4 *)FUN_00100194(8), puVar7 == (undefined4 *)0x0))
    goto LAB_00123084;
    *puVar7 = 0;
    puVar7[1] = 0;
    *puVar7 = local_2c;
LAB_00123010:
    iVar9 = local_28;
    iVar3 = DAT_001230d8;
    wrap_ArbitrateAddress_0011e2e0(iVar5);
    if (*piVar4 != 0x80) {
      *(int *)(*(int *)(local_10 + 600) + *piVar4 * 4) = iVar9;
      *(undefined4 **)(iVar3 + *piVar4 * 4 + 0x1a25c) = puVar7;
      *piVar4 = *piVar4 + 1;
      software_interrupt(SignalEvent);
      if (*piVar13 < 0) {
        wrap_Break();
      }
    }
    wrap_ArbitrateAddress_0011dce8(iVar5);
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
