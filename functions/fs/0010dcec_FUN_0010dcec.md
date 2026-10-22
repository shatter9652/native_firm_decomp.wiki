# `FUN_0010dcec`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0010dcec` |
| Size | `0x44` bytes |
| Kind | wrapper (single call) |
| Source | [`0010dcec_FUN_0010dcec.c`](../../../src/fs/c/0010dcec_FUN_0010dcec.c) |

## Signature

```c
int FUN_0010dcec(undefined4 param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0011971c FUN_0011971c`

## Callees

- `00119770 FUN_00119770`

## Referenced data

- `0010dd30 undefined4`
- `0013414c undefined4`
- `00134150 undefined4`

## Decompiled body

```c
int FUN_0010dcec(undefined4 param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  uint uVar2;
  undefined4 local_30;
  undefined4 local_2c;
  undefined4 local_28;
  undefined4 local_24;
  undefined4 *local_20;
  undefined4 local_1c;
  undefined4 uStack_18;
  
  uVar2 = 0;
  local_2c = *DAT_0010dd30;
  local_28 = DAT_0010dd30[1];
  local_24 = param_1;
  local_20 = param_2;
  local_1c = param_3;
  uStack_18 = param_4;
  do {
    iVar1 = FUN_00119770(local_24,&local_30,local_1c);
    if (-1 < iVar1) {
      *local_20 = local_30;
      return 0;
    }
    uVar2 = uVar2 + 1;
  } while (uVar2 < 3);
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
