# `FUN_0010fefe`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0010fefe` |
| Size | `0x5c` bytes |
| Kind | regular |
| Source | [`0010fefe_FUN_0010fefe.c`](../../../src/fs/c/0010fefe_FUN_0010fefe.c) |

## Signature

```c
void FUN_0010fefe(int param_1);
```

## Callers

- `0010fea4 FUN_0010fea4`

## Callees

- `001178b4 FUN_001178b4`
- `001184be FUN_001184be`
- `00117a98 FUN_00117a98`
- `001179e8 FUN_001179e8`

## Decompiled body

```c
void FUN_0010fefe(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  undefined4 uVar3;
  undefined1 local_60;
  undefined1 local_5f;
  undefined1 auStack_20 [12];
  
  FUN_00117a98(auStack_20,0,**(undefined4 **)(param_1 + 0x10));
  iVar1 = FUN_001179e8(*(undefined4 *)(param_1 + 0x20),auStack_20);
  if (-1 < iVar1) {
    uVar2 = FUN_001184be(0);
    uVar3 = FUN_001184be(*(undefined4 *)(*(int *)(param_1 + 0x10) + 8));
    local_60 = 0;
    local_5f = 0;
    FUN_001178b4(*(undefined4 *)(param_1 + 0x20),&local_60,auStack_20,
                 *(undefined4 *)(*(int *)(param_1 + 0x10) + 4),0x1000,0,
                 *(undefined4 *)(*(int *)(param_1 + 0x10) + 8),uVar2,uVar3,1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
