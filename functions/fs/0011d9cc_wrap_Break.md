# `wrap_Break`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011d9cc` |
| Size | `0x68` bytes |
| Kind | regular |
| Source | [`0011d9cc_wrap_Break.c`](../../../src/fs/c/0011d9cc_wrap_Break.c) |

## Signature

```c
void wrap_Break(uint param_1);
```

## Callers

- `00124374 FUN_00124374`
- `00126334 wrap_Break_00126334`
- `00114720 FUN_00114720`
- `0012f23c wrap_Break_0012f23c`
- `00118894 FUN_00118894`
- `00122ad0 ref_fs_USER`
- `00115ac0 FUN_00115ac0`
- `00114d10 FUN_00114d10`
- `001238b0 FUN_001238b0`
- `0012342c FUN_0012342c`
- `001276cc FUN_001276cc`
- `0013149c FUN_0013149c`
- `00124170 FUN_00124170`

## Callees

- `001157b4 Break`
- `0011e1a8 Break`

## Referenced data

- `0011da34 undefined4`
- `0011da38 undefined4`
- `00136068 undefined1`

## Decompiled body

```c
void wrap_Break(uint param_1)

{
  uint uVar1;
  undefined4 unaff_lr;
  
  uVar1 = param_1 >> 0x1b;
  if ((param_1 & 0x80000000) != 0) {
    uVar1 = uVar1 - 0x20;
  }
  if ((*(byte *)(DAT_0011da34 + 0x14) & 1) == 0 && *DAT_0011da38 == '\0') {
    if (uVar1 == 0xffffffff) {
      nn::svc::Break(param_1,0,unaff_lr);
    }
    nn::svc::Break();
    return;
  }
  if (uVar1 != 0xfffffff9 && uVar1 != 1) {
    nn::svc::Break(param_1,0,unaff_lr);
    return;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
