# `ref_PxiFS0`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001000b4` |
| Size | `0xa8` bytes |
| Kind | regular |
| Source | [`001000b4_ref_PxiFS0.c`](../../../src/fs/c/001000b4_ref_PxiFS0.c) |

## Signature

```c
void ref_PxiFS0(int param_1,undefined4 param_2);
```

## Callers

- `00123284 FUN_00123284`

## Callees

- `0011e458 FUN_0011e458`
- `0011e520 FUN_0011e520`
- `0011e460 FUN_0011e460`
- `0011e608 FUN_0011e608`

## Referenced strings

```
001340fc "PxiFS0"
00134103 "PxiFS1"
0013410a "PxiFSB"
00134111 "PxiFSR"
```

## Referenced data

- `0010015c undefined4`

## Decompiled body

```c
void ref_PxiFS0(int param_1,undefined4 param_2)

{
  int iVar1;
  
  FUN_0011e520(param_1 + 0x18,DAT_0010015c,0);
  FUN_0011e520(param_1 + 0x20,DAT_0010015c + 7,0);
  FUN_0011e520(param_1 + 0x30,DAT_0010015c + 0xe,0x10);
  FUN_0011e520(param_1 + 0x28,DAT_0010015c + 0x15,0xfffffff0);
  *(undefined4 *)(param_1 + 4) = param_2;
  FUN_0011e608(param_1 + 8);
  *(undefined4 *)(param_1 + 0x14) = 0;
  FUN_0011e460(param_1 + 0x38,param_1 + 0xd4,1);
  iVar1 = param_1 + 0x6c;
  FUN_0011e460(iVar1,param_1 + 0xd8,2);
  FUN_0011e460(param_1 + 0xa0,param_1 + 0xe0,1);
  FUN_0011e458(param_1 + 0x38,param_1 + 0x28);
  FUN_0011e458(iVar1,param_1 + 0x18);
  FUN_0011e458(iVar1,param_1 + 0x20);
  FUN_0011e458(param_1 + 0xa0,param_1 + 0x30);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
