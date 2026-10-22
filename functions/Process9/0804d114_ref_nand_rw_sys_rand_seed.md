# `ref_nand_rw_sys_rand_seed`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804d114` |
| Size | `0x198` bytes |
| Kind | regular |
| Source | [`0804d114_ref_nand_rw_sys_rand_seed.c`](../../../src/Process9/c/0804d114_ref_nand_rw_sys_rand_seed.c) |

## Signature

```c
undefined4 ref_nand_rw_sys_rand_seed(uint param_1,uint param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `08061976 FUN_08061976`
- `080570ce FUN_080570ce`
- `08061bf4 thunk_FUN_08061bf4`
- `0805a184 FUN_0805a184`
- `08060c58 FUN_08060c58`
- `0804ce98 FUN_0804ce98`
- `0804cf40 thunk_FUN_0804cf40`
- `0805df58 FUN_0805df58`
- `0805a070 FUN_0805a070`
- `0804cc3c FUN_0804cc3c`
- `08056774 FUN_08056774`

## Referenced strings

```
0808e438 "nand:/rw/sys/rand_seed"
```

## Referenced data

- `0804d2ac undefined4`
- `080c2a20 undefined4`
- `0804d2b0 undefined4`
- `08094c8e undefined1`
- `0804d2b4 undefined4`
- `0809005c undefined *`
- `08090068 undefined4`
- `0809006c undefined4`
- `0804d2b8 undefined4`

## Decompiled body

```c
undefined4 ref_nand_rw_sys_rand_seed(uint param_1,uint param_2)

{
  undefined4 *puVar1;
  int iVar2;
  uint uVar3;
  uint uVar4;
  uint local_1a4;
  int local_1a0 [10];
  undefined4 local_178;
  undefined4 local_174;
  undefined4 local_170;
  undefined4 local_16c;
  undefined4 local_168;
  undefined4 local_164;
  undefined4 local_160;
  undefined4 local_15c;
  undefined4 local_158;
  undefined4 local_154;
  undefined4 local_150;
  undefined4 local_14c;
  undefined4 local_148;
  undefined4 local_144;
  undefined4 local_140;
  undefined4 local_13c;
  undefined1 auStack_138 [256];
  uint auStack_38 [8];
  
  puVar1 = DAT_0804d2ac;
  FUN_08061976(DAT_0804d2ac);
  uVar4 = 0;
  FUN_08056774(auStack_38,param_1,param_2);
  iVar2 = FUN_0804cc3c(param_1);
  if (iVar2 < 0) {
    thunk_FUN_08061bf4();
  }
  if (*DAT_0804d2b0 != '\0') {
    *DAT_0804d2b0 = '\0';
    local_1a0[2] = 0;
    local_1a0[1] = 0;
    local_1a0[3] = 0;
    local_1a0[4] = 0;
    local_1a0[0] = *DAT_0804d2b4;
    *(int *)((int)local_1a0 + *(int *)(local_1a0[0] + -0x30)) = DAT_0804d2b4[3];
    local_1a0[7] = 0;
    local_1a0[8] = 0;
    local_1a0[5] = 0;
    local_1a0[6] = 0;
    iVar2 = FUN_0805a070((uint *)(local_1a0 + 1),DAT_0804d2b8,1);
    if (-1 < iVar2) {
      local_178 = 0;
      local_174 = 0;
      local_170 = 0;
      local_16c = 0;
      local_168 = 0;
      local_164 = 0;
      local_160 = 0;
      local_15c = 0;
      local_158 = 0;
      local_154 = 0;
      local_150 = 0;
      local_14c = 0;
      local_148 = 0;
      local_144 = 0;
      local_140 = 0;
      local_13c = 0;
      iVar2 = FUN_0804ce98((uint *)(local_1a0 + 1),(int *)&local_1a4,(int)&local_178,0x40);
      FUN_0805a184((uint *)(local_1a0 + 1));
      if ((-1 < iVar2) && (local_1a4 < 0x41)) {
        thunk_FUN_0804cf40(&local_178,local_1a4);
      }
    }
    FUN_0805a184((uint *)(local_1a0 + 1));
  }
  for (; param_2 != 0; param_2 = param_2 - uVar3) {
    uVar3 = param_2;
    if (0xff < param_2) {
      uVar3 = 0x100;
    }
    FUN_0805df58();
    FUN_080570ce(auStack_38,uVar4,auStack_138,uVar3);
    uVar4 = uVar4 + uVar3;
  }
  FUN_08060c58(puVar1);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
