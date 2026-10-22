# `ref_nand_rw_sys_rand_seed_08085b5c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085b5c` |
| Size | `0xe0` bytes |
| Kind | regular |
| Source | [`08085b5c_ref_nand_rw_sys_rand_seed_08085b5c.c`](../../../src/Process9/c/08085b5c_ref_nand_rw_sys_rand_seed_08085b5c.c) |

## Signature

```c
void ref_nand_rw_sys_rand_seed_08085b5c(void);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0805a184 FUN_0805a184`
- `0805b548 FUN_0805b548`
- `0805a414 FUN_0805a414`
- `0805a070 FUN_0805a070`
- `0804c698 FUN_0804c698`

## Referenced strings

```
0808e438 "nand:/rw/sys/rand_seed"
```

## Referenced data

- `08085c3c undefined4`
- `080900cc undefined *`
- `080900d8 undefined4`
- `080900dc undefined4`
- `08085c40 undefined4`

## Decompiled body

```c
void ref_nand_rw_sys_rand_seed_08085b5c(void)

{
  int iVar1;
  int local_74 [25];
  byte local_10 [4];
  int iStack_c;
  
  FUN_0804c698((uint *)(local_74 + 9),local_10);
  while (local_10[0] < 0x40) {
    FUN_0805a414();
    FUN_0804c698((uint *)(local_74 + 9),local_10);
  }
  local_74[2] = 0;
  local_74[1] = 0;
  local_74[3] = 0;
  local_74[4] = 0;
  local_74[0] = *DAT_08085c3c;
  *(int *)((int)local_74 + *(int *)(local_74[0] + -0x30)) = DAT_08085c3c[3];
  local_74[7] = 0;
  local_74[8] = 0;
  local_74[5] = 0;
  local_74[6] = 0;
  iVar1 = FUN_0805a070((uint *)(local_74 + 1),DAT_08085c40,6);
  if (-1 < iVar1) {
    FUN_0805b548((uint *)(local_74 + 1),&iStack_c,(int)(local_74 + 9),0x40,1);
    FUN_0805a184((uint *)(local_74 + 1));
  }
  FUN_0805a184((uint *)(local_74 + 1));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
