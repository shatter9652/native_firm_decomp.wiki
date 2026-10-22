# `ref_disabled`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805fb40` |
| Size | `0x1c8` bytes |
| Kind | regular |
| Source | [`0805fb40_ref_disabled.c`](../../../src/Process9/c/0805fb40_ref_disabled.c) |

## Signature

```c
int ref_disabled(int *param_1,uint param_2,uint param_3);
```

## Callers

- `08074c78 FUN_08074c78`
- `08029104 FUN_08029104`
- `08057420 FUN_08057420`

## Callees

- `08061dbc FUN_08061dbc`
- `08061090 FUN_08061090`
- `08061b1c FUN_08061b1c`
- `08061cc8 FUN_08061cc8`
- `08061238 FUN_08061238`
- `080602ca FUN_080602ca`
- `08061b7c FUN_08061b7c`
- `08060fb4 FUN_08060fb4`
- `08061b48 FUN_08061b48`
- `0805fafc FUN_0805fafc`
- `08061c8c FUN_08061c8c`
- `08061cec FUN_08061cec`

## Referenced strings

```
08093614 "/data"
08093632 "/disabled"
0805fd14 "/extdata"
0805fd28 "/sysdata"
```

## Referenced data

- `0805fd08 undefined4`
- `0808f038 undefined4`
- `0808f040 undefined4`
- `0805fd0c undefined4`

## Decompiled body

```c
int ref_disabled(int *param_1,uint param_2,uint param_3)

{
  int iVar1;
  undefined4 *puVar2;
  undefined4 *puVar3;
  undefined *puVar4;
  int *piVar5;
  uint uVar6;
  wchar16 *pwVar7;
  uint uVar8;
  uint extraout_r3;
  ushort *puVar9;
  int *piVar10;
  int *piVar11;
  undefined4 auStack_2a8 [3];
  int *local_29c;
  uint local_298 [3];
  int *local_28c;
  int local_288;
  int local_284 [3];
  int local_278 [2];
  ushort local_270 [276];
  undefined4 local_48;
  undefined4 local_44;
  uint local_40 [4];
  undefined4 auStack_30 [4];
  int *piStack_20;
  uint local_1c;
  uint local_18;
  
  local_298[2] = *param_1;
  local_44 = 0;
  local_48 = 0;
  local_298[0] = 0;
  local_298[1] = 0;
  piStack_20 = param_1;
  local_1c = param_2;
  local_18 = param_3;
  iVar1 = FUN_0805fafc(param_1,local_298);
  if (iVar1 < 0) goto LAB_0805fb66;
  puVar2 = (undefined4 *)FUN_080602ca(&local_48,local_298);
  piVar10 = (int *)0x0;
  piVar11 = (int *)0x0;
  FUN_08061c8c(auStack_2a8,(int *)*param_1,*puVar2,puVar2[1],0,0);
  piVar5 = local_29c;
  puVar2 = DAT_0805fd08;
  iVar1 = DAT_0805fd0c;
  if (local_29c != (int *)0x0) {
    puVar3 = FUN_08061b7c(local_284,(short *)*DAT_0805fd08);
    iVar1 = (**(code **)(*piVar5 + 0x14))(piVar5,&local_28c,puVar3);
    if (-1 < iVar1) {
      FUN_08061cec(local_284,(short *)*puVar2);
      FUN_08061b48((undefined4 *)&stack0xfffffd54,local_284);
      FUN_08061b1c((int *)(*piVar11 + 4),(short *)puVar2[2]);
      piVar5 = local_29c;
      puVar2 = FUN_08061b7c(local_40,*(short **)(local_284[0] + 4));
      iVar1 = (**(code **)(*piVar5 + 0x28))(piVar5,&stack0xfffffd50,puVar2);
      if (-1 < iVar1) {
        if ((char)piVar10 == '\0') {
          piVar5 = local_284;
LAB_0805fd02:
          FUN_08061cc8(piVar5);
          while( true ) {
            iVar1 = (**(code **)(*local_28c + 8))(local_28c,local_278,local_270,1);
            if (iVar1 < 0) {
              (**(code **)(*local_29c + 0x18))(local_29c,local_28c);
              goto LAB_0805fc68;
            }
            if (local_278[0] == 0) break;
            puVar9 = local_270;
            puVar4 = FUN_08061238();
            FUN_08061dbc(local_40,(uint *)(puVar4 + 0x10),0x10,extraout_r3);
            uVar8 = 0;
            do {
              iVar1 = 0;
              do {
                uVar6 = local_40[uVar8] >> ((7 - iVar1) * 4 & 0xffU) & 0xf;
                if (uVar6 < 10) {
                  uVar6 = uVar6 + 0x30;
                }
                else {
                  uVar6 = uVar6 + 0x57;
                }
                if (*puVar9 != uVar6) {
                  FUN_08061cec(&local_288,(short *)*DAT_0805fd08);
                  FUN_08061b48((undefined4 *)&stack0xfffffd50,&local_288);
                  FUN_08061b1c((int *)(*piVar10 + 4),(short *)&DAT_0805fd10);
                  FUN_08061b1c((int *)(*piVar10 + 4),(short *)local_270);
                  if ((local_1c & ~local_18) == 0) {
                    if ((local_18 & ~local_1c) != 0) {
                      FUN_08061b48((undefined4 *)&stack0xfffffd50,&local_288);
                      pwVar7 = L"/sysdata";
                      iVar1 = *piVar10;
                      goto LAB_0805fce4;
                    }
                  }
                  else {
                    FUN_08061b48((undefined4 *)&stack0xfffffd50,&local_288);
                    pwVar7 = L"/extdata";
                    iVar1 = *piVar10;
LAB_0805fce4:
                    FUN_08061b1c((int *)(iVar1 + 4),pwVar7);
                  }
                  piVar5 = local_29c;
                  puVar2 = FUN_08061b7c(auStack_30,*(short **)(local_288 + 4));
                  (**(code **)(*piVar5 + 0x24))(piVar5,0,puVar2);
                  piVar5 = &local_288;
                  goto LAB_0805fd02;
                }
                puVar9 = puVar9 + 1;
                iVar1 = iVar1 + 1;
              } while (iVar1 < 8);
              uVar8 = uVar8 + 1;
            } while (uVar8 < 4);
          }
          (**(code **)(*local_29c + 0x18))(local_29c,local_28c);
          iVar1 = 0;
          goto LAB_0805fc68;
        }
        iVar1 = 0;
      }
      FUN_08061cc8(local_284);
    }
  }
LAB_0805fc68:
  FUN_08061090(auStack_2a8);
LAB_0805fb66:
  FUN_08060fb4(local_298);
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
