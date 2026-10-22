# `ref_Nintendo_CA_G3`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803b51c` |
| Size | `0x2b2` bytes |
| Kind | regular |
| Source | [`0803b51c_ref_Nintendo_CA_G3.c`](../../../src/Process9/c/0803b51c_ref_Nintendo_CA_G3.c) |

## Signature

```c
int ref_Nintendo_CA_G3(uint *param_1,int param_2,uint param_3);
```

## Callers

- `0804b524 ref_Nintendo`

## Callees

- `08062f00 FUN_08062f00`
- `0805a5a4 FUN_0805a5a4`
- `08061d68 FUN_08061d68`
- `0805960c FUN_0805960c`
- `0808106a FUN_0808106a`
- `08058f1c FUN_08058f1c`
- `080596a0 FUN_080596a0`
- `0804fb7c FUN_0804fb7c`
- `080596c0 FUN_080596c0`
- `0805908a FUN_0805908a`
- `0804b988 FUN_0804b988`
- `08059632 FUN_08059632`
- `0805a7e0 FUN_0805a7e0`
- `08050950 ref_Nintendo_08050950`
- `08059234 FUN_08059234`

## Referenced strings

```
08095440 "Nintendo CA - G3"
0803b7e0 "%s-%s"
0803b7f0 "Nintendo"
```

## Referenced data

- `0803b7d8 undefined4`
- `0803b7dc undefined4`
- `08095554 undefined4`
- `08095558 undefined4`
- `080eeec8 undefined4`
- `080eee20 undefined4`
- `0803b7e8 undefined4`
- `0803b7fc undefined4`
- `0803b810 undefined4`

## Decompiled body

```c
int ref_Nintendo_CA_G3(uint *param_1,int param_2,uint param_3)

{
  int iVar1;
  int iVar2;
  undefined4 extraout_r1;
  undefined4 extraout_r2;
  int *piVar3;
  undefined4 extraout_r3;
  uint extraout_r3_00;
  uint *extraout_r3_01;
  int iVar4;
  uint uVar5;
  undefined8 uVar6;
  int local_134;
  uint *local_130;
  int iStack_12c;
  uint *local_128 [13];
  uint local_f4;
  uint local_f0;
  uint *local_ec;
  uint *local_e8;
  uint *local_e4;
  uint local_e0;
  int local_dc [2];
  uint local_d4;
  int *local_d0;
  uint *local_c8;
  uint auStack_c4 [16];
  uint local_84 [8];
  uint auStack_64 [16];
  int iStack_24;
  uint *puStack_20;
  int local_1c;
  uint local_18;
  
  local_e0 = 0;
  local_f0 = 0;
  local_f4 = 0;
  puStack_20 = param_1;
  local_1c = param_2;
  local_18 = param_3;
  iVar1 = FUN_08059234(param_1,&local_e4,&local_ec);
  if (iVar1 == 0) {
    iVar4 = 1;
    iVar1 = -8;
    local_134 = 0;
    local_130 = param_1;
    do {
      iVar2 = FUN_0805a7e0(local_e4,(uint *)&DAT_0803b7d0,0x40);
      if (iVar2 == 0) {
        (&local_134)[iVar4 * 2] = 2;
        (&local_130)[iVar4 * 2] = (uint *)0x0;
        break;
      }
      iVar2 = FUN_0805a7e0(local_e4,DAT_0803b7d8,0x40);
      if (iVar2 == 0) {
        (&local_134)[iVar4 * 2] = 3;
        (&local_130)[iVar4 * 2] = (uint *)0x0;
        iVar2 = FUN_08059632(&local_f4,1,2);
        if (iVar2 == 0) {
          uVar6 = FUN_080596a0((int)DAT_0803b7d8 + 0x11,DAT_0803b7d8 + -0x28,local_f4,extraout_r3);
          iVar2 = (int)uVar6;
          if (iVar2 == 0) break;
        }
        iVar1 = FUN_080596c0(iVar2);
        goto LAB_0803b7be;
      }
      uVar5 = 0;
      do {
        piVar3 = *(int **)(DAT_0803b7dc + uVar5 * 4);
        if (*piVar3 != 0) {
          FUN_0805a5a4((undefined1 *)auStack_64,0x40,"%s-%s",(uint)(piVar3 + 0x12));
          iVar2 = FUN_0805a7e0(auStack_64,local_e4,0x40);
          if (iVar2 == 0) {
            (&local_134)[iVar4 * 2] = 1;
            local_e4 = *(uint **)(DAT_0803b7dc + uVar5 * 4);
            (&local_130)[iVar4 * 2] = local_e4;
            local_e4 = local_e4 + 0x12;
            if (uVar5 < 3) goto LAB_0803b62e;
            break;
          }
        }
        uVar5 = uVar5 + 1;
      } while (uVar5 < 3);
      FUN_08061d68(auStack_c4,0x40);
      FUN_0808106a((char *)auStack_c4,(char *)local_e4,0x40);
      iVar2 = ref_Nintendo_08050950
                        (auStack_c4,1,local_1c,local_18,&local_e8,&iStack_24,(uint *)&local_c8);
      if (iVar2 != 0) goto LAB_0803b7be;
      (&local_134)[iVar4 * 2] = 0;
      (&local_130)[iVar4 * 2] = local_e8;
      local_e4 = local_c8;
LAB_0803b62e:
      iVar4 = iVar4 + 1;
    } while (iVar4 < 8);
    if ((iVar4 != 8) &&
       ((uVar5 = local_d4, iVar2 = iVar4, (&local_134)[iVar4 * 2] == 2 ||
        ((&local_134)[iVar4 * 2] == 3)))) {
joined_r0x0803b64a:
      do {
        iVar2 = iVar2 + -1;
        if (iVar2 < 0) {
          iVar1 = 0;
          local_d4 = uVar5;
          break;
        }
        local_d0 = &local_134 + iVar2 * 2;
        iVar1 = (&iStack_12c)[iVar2 * 2];
        if (iVar1 == 0) {
          local_d4 = local_e0;
          if (local_e0 != 0) goto LAB_0803b672;
LAB_0803b75a:
          local_d4 = uVar5;
          iVar1 = -2;
          break;
        }
        if (iVar1 == 1) {
          local_d4 = *(uint *)((&iStack_12c)[iVar2 * 2 + 1] + 4);
        }
        else {
          local_d4 = DAT_0803b7e8;
          if ((iVar1 != 2) && (local_d4 = local_f4, iVar1 != 3)) goto LAB_0803b75a;
        }
LAB_0803b672:
        iVar1 = (&local_134)[iVar2 * 2];
        uVar5 = local_d4;
        if ((iVar1 == 2) || (iVar1 == 3)) goto LAB_0803b75a;
        if (iVar1 == 1) {
          local_e0 = (&local_130)[iVar2 * 2][1];
          goto joined_r0x0803b64a;
        }
        iVar1 = FUN_08058f1c((&local_130)[iVar2 * 2],&local_e4,&local_ec,(undefined4 *)0x0,local_dc,
                             (uint *)0x0);
        if (iVar1 != 0) break;
        if (iVar4 - iVar2 == 1) {
          iVar1 = FUN_0805a7e0(local_ec,(uint *)&DAT_0803b7ec,2);
          piVar3 = DAT_0803b7fc;
          if (iVar1 == 0) goto LAB_0803b734;
          iVar1 = FUN_0805a7e0(local_ec,(uint *)"Nintendo",8);
          uVar5 = local_d4;
          if (iVar1 != 0) goto LAB_0803b75a;
          iVar1 = FUN_0804b988((char *)local_ec,extraout_r1,extraout_r2,extraout_r3_00);
          if (iVar1 != 0) goto LAB_0803b74a;
          iVar1 = -6;
          break;
        }
        if (iVar4 - iVar2 != 2) {
LAB_0803b74a:
          if (local_dc[0] == 0x100) {
            uVar5 = 2;
          }
          else {
            uVar5 = local_d4;
            if (local_dc[0] != 0x3c) goto LAB_0803b75a;
            uVar5 = 4;
          }
          iVar1 = FUN_08059632(&local_e0,1,uVar5);
          if (iVar1 == 0) {
            local_84[local_f0] = local_e0;
            local_f0 = local_f0 + 1;
            if (local_d4 == local_f4) {
              iVar1 = FUN_08062f00((uint)local_d0[1],local_d4,local_e0,extraout_r3_01);
            }
            else {
              iVar1 = FUN_0805908a((uint *)local_d0[1],local_d4,local_e0);
            }
            uVar5 = local_d4;
            if (iVar1 == 0) goto joined_r0x0803b64a;
          }
          iVar1 = FUN_080596c0(iVar1);
          break;
        }
        iVar1 = FUN_0805a7e0(local_ec,(uint *)&DAT_0803b800,2);
        piVar3 = DAT_0803b810;
        if (iVar1 != 0) {
          iVar1 = FUN_0805a7e0(local_ec,(uint *)&DAT_0803b804,2);
          if (iVar1 != 0) {
            iVar1 = FUN_0805a7e0(local_ec,(uint *)&DAT_0803b808,2);
            if (iVar1 != 0) {
              FUN_0805a7e0(local_ec,(uint *)&DAT_0803b80c,2);
            }
            goto LAB_0803b74a;
          }
          piVar3 = DAT_0803b7fc + 0x2a;
        }
LAB_0803b734:
        if (piVar3 == (int *)0x0) goto LAB_0803b74a;
        iVar1 = FUN_0804fb7c(piVar3,local_d4,(uint *)local_d0[1],&local_e0);
        uVar5 = local_d4;
      } while (iVar1 == 0);
      for (uVar5 = 0; uVar5 < local_f0; uVar5 = uVar5 + 1) {
        FUN_0805960c(local_84[uVar5]);
      }
    }
  }
LAB_0803b7be:
  if (local_f4 != 0) {
    FUN_0805960c(local_f4);
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
