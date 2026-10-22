# `ref_Loader`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000054` |
| Size | `0x35c` bytes |
| Kind | regular |
| Source | [`14000054_ref_Loader.c`](../../../src/loader/c/14000054_ref_Loader.c) |

## Signature

```c
void ref_Loader(void);
```

## Callers

- `14000000 ctr_entry`

## Callees

- `14001994 FUN_14001994`
- `14000540 ref_fs_REG`
- `14000468 AcceptSession`
- `140004a4 ref_fs_LDR`
- `140006a8 FUN_140006a8`
- `140007e8 FUN_140007e8`
- `14001adc FUN_14001adc`
- `14000480 ReplyAndReceive`
- `14000794 FUN_14000794`
- `14001d08 Break`
- `140018c8 FUN_140018c8`
- `14000738 FUN_14000738`
- `140005b8 FUN_140005b8`
- `140005ec FUN_140005ec`

## Supervisor calls

- `svc 0x23`

## Referenced strings

```
14004038 "Loader"
```

## Referenced data

- `140003b0 undefined4`
- `1400530c undefined4`
- `140003b8 undefined4`
- `140003b4 undefined4`
- `1400402c undefined4`
- `14004028 undefined4`
- `140003bc undefined4`
- `1400643c undefined4`
- `140003c0 undefined4`
- `14005b40 undefined4`
- `140003c4 undefined4`
- `140003c8 undefined4`
- `14004018 undefined4`
- `1400401c undefined4`
- `1400634c undefined4`
- `14006350 undefined4`
- `14006354 undefined4`
- `140003cc undefined4`
- `14005324 undefined4`
- `140003d0 undefined4`
- `14006438 undefined4`
- `14005300 undefined4`
- `14004014 undefined4`
- `14006440 undefined4`
- `140003d4 undefined4`
- `140003d8 undefined4`
- `14005308 undefined4`
- `14004030 undefined *`
- `14005314 undefined4`
- `14005310 undefined4`
- `140003dc undefined4`

## Decompiled body

```c
void ref_Loader(void)

{
  int *piVar1;
  int *piVar2;
  int iVar3;
  undefined4 uVar4;
  undefined4 uVar5;
  int iVar6;
  int *piVar7;
  int iVar8;
  undefined4 *puVar9;
  int iVar10;
  undefined4 uVar11;
  int *piVar12;
  undefined4 *puVar13;
  int local_30;
  undefined1 auStack_2c [4];
  int local_28;
  
  *DAT_140003b0 = '\0';
  iVar3 = FUN_14001994();
  if (iVar3 < 0) {
    nn::svc::Break();
  }
  piVar1 = DAT_140003b4;
  uVar4 = DAT_140003b8[1];
  uVar11 = *DAT_140003b8;
  piVar12 = DAT_140003b4 + 1;
  uVar5 = FUN_14001adc(uVar11);
  local_30 = (int)(char)uVar4;
  iVar6 = FUN_140018c8();
  iVar3 = DAT_140003bc;
  if (iVar6 != 0) {
    iVar3 = FUN_14000738(piVar12,uVar11,uVar5,local_30);
  }
  if (iVar3 < 0) {
    nn::svc::Break();
  }
  ref_fs_LDR();
  ref_fs_REG(DAT_140003c0);
  iVar3 = DAT_140003c8;
  piVar12 = DAT_140003c4;
  iVar6 = DAT_140003c4[1];
  iVar10 = DAT_140003c4[2];
  *(undefined1 **)(DAT_140003c8 + 0x10) = auStack_2c;
  *(int *)(iVar3 + 0x14) = iVar6;
  *(int *)(iVar3 + 0x18) = iVar10;
  iVar3 = FUN_140006a8(DAT_140003c8,0x100);
  if (iVar3 < 0) {
    nn::svc::Break();
  }
  iVar3 = FUN_140005b8(DAT_140003cc);
  if (iVar3 < 0) {
    nn::svc::Break();
  }
  piVar2 = DAT_140003d0;
  *piVar1 = *DAT_140003cc;
  *piVar2 = 2;
  piVar1[2] = *piVar12;
  iVar3 = *piVar12;
LAB_14000154:
  do {
    while( true ) {
      if (iVar3 == *piVar12) {
        if ((*DAT_140003b0 != '\0') && (*piVar2 == 2)) {
          uVar5 = *DAT_140003b8;
          uVar4 = FUN_14001adc(uVar5);
          iVar6 = FUN_140018c8();
          iVar3 = DAT_140003bc;
          if (iVar6 != 0) {
            iVar3 = FUN_14000794(uVar5,uVar4);
          }
          if (iVar3 < 0) {
            nn::svc::Break();
          }
          software_interrupt(CloseHandle);
          iVar3 = FUN_140007e8(piVar1[1]);
          if (iVar3 < 0) {
            nn::svc::Break();
          }
          if (*DAT_140003cc != 0) {
            software_interrupt(CloseHandle);
            *DAT_140003cc = 0;
          }
          return;
        }
        iVar6 = coproc_movefrom_User_R_Thread_and_Process_ID();
        *(undefined4 *)(iVar6 + 0x80) = DAT_140003d4;
      }
      iVar6 = nn::svc::ReplyAndReceive(&local_30,DAT_140003b4,*piVar2);
      iVar10 = *piVar12;
      if (-1 < iVar6) break;
      if (iVar6 != DAT_140003dc) goto joined_r0x140003a8;
      iVar6 = local_30;
      if (local_30 == -1) {
        iVar8 = 2;
        if (2 < *piVar2) {
          do {
            iVar6 = iVar8;
            if (piVar1[iVar8] == iVar3) break;
            iVar8 = iVar8 + 1;
            iVar6 = local_30;
          } while (iVar8 < *piVar2);
        }
      }
      iVar3 = *piVar2 + -1;
      puVar13 = (undefined4 *)(DAT_140003d8 + (iVar6 + -2) * 8);
      software_interrupt(CloseHandle);
      if (iVar6 != iVar3) {
        puVar9 = (undefined4 *)(DAT_140003d8 + (*piVar2 + -3) * 8);
        piVar1[iVar6] = piVar1[iVar3];
        uVar4 = puVar9[1];
        *puVar13 = *puVar9;
        puVar13[1] = uVar4;
      }
      *piVar2 = iVar3;
      iVar3 = iVar10;
    }
    if (1 < local_30) {
      piVar7 = (int *)(DAT_140003d8 + (local_30 + -2) * 8);
      (*(code *)DAT_140003b8[*piVar7 * 4 + 2])(piVar7[1]);
      iVar3 = piVar1[local_30];
      goto LAB_14000154;
    }
    if (local_30 < 1) {
      iVar3 = iVar10;
      if (-1 < local_30) {
        iVar6 = FUN_140005ec();
joined_r0x140003a8:
        iVar3 = iVar10;
        if (iVar6 < 0) {
          nn::svc::Break();
        }
      }
    }
    else {
      local_28 = 0;
      iVar6 = local_30 + -1;
      iVar3 = nn::svc::AcceptSession(&local_28,piVar1[local_30]);
      if (iVar3 < 0) {
        nn::svc::Break();
      }
      iVar3 = DAT_140003c0;
      iVar8 = *piVar2;
      if (iVar8 + -2 < 1) {
        piVar7 = (int *)(DAT_140003d8 + (iVar8 + -2) * 8);
        piVar1[iVar8] = local_28;
        piVar7[1] = iVar3;
        *piVar7 = iVar6;
        *piVar2 = iVar8 + 1;
        iVar3 = iVar10;
      }
      else {
        software_interrupt(CloseHandle);
        iVar3 = iVar10;
      }
    }
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
