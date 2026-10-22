# `ref_title_0805bd6c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805bd6c` |
| Size | `0xbc` bytes |
| Kind | regular |
| Source | [`0805bd6c_ref_title_0805bd6c.c`](../../../src/Process9/c/0805bd6c_ref_title_0805bd6c.c) |

## Signature

```c
void ref_title_0805bd6c(int param_1,int *param_2);
```

## Callers

- `0804ffa8 FUN_0804ffa8`
- `0806daa8 ref_content_0806daa8`
- `08051de0 ref_content`
- `0802eba0 FUN_0802eba0`

## Callees

- `0805b9e8 FUN_0805b9e8`
- `0805c458 FUN_0805c458`
- `0806069c FUN_0806069c`
- `08061b1c FUN_08061b1c`
- `08061b48 FUN_08061b48`

## Referenced strings

```
0805be28 "/title/"
```

## Decompiled body

```c
void ref_title_0805bd6c(int param_1,int *param_2)

{
  undefined4 *puVar1;
  int *piVar2;
  int iVar3;
  short sVar4;
  uint uVar5;
  int iVar6;
  uint uVar7;
  int iVar8;
  uint local_38 [4];
  undefined2 local_28;
  int *local_24;
  uint local_20;
  uint local_1c;
  
  FUN_0805b9e8(&local_20,*(undefined4 *)(param_1 + 0x10),*(undefined4 *)(param_1 + 0xc),
               *(undefined4 *)(param_1 + 0x10));
  if ((*(int *)(param_1 + 0x20) == 0) || ((*(uint *)(param_1 + 8) & 0xff) == 1)) {
    puVar1 = FUN_08061b48(local_38,param_2);
    piVar2 = FUN_08061b1c((int *)(*(int *)*puVar1 + 4),L"/title/");
    piVar2 = FUN_0805c458(piVar2,local_1c);
    piVar2 = FUN_08061b1c(piVar2,L"/");
    FUN_0805c458(piVar2,local_20);
    if (*(int *)(param_1 + 0x20) == 0) {
      return;
    }
  }
  FUN_08061b48(&local_24,param_2);
  uVar7 = *(uint *)(param_1 + 0x20);
  iVar6 = *local_24;
  iVar3 = 0;
  do {
    uVar5 = uVar7 >> ((7 - iVar3) * 4 & 0xffU) & 0xf;
    sVar4 = (short)uVar5;
    if (uVar5 < 10) {
      sVar4 = sVar4 + 0x30;
    }
    else {
      sVar4 = sVar4 + 0x57;
    }
    iVar8 = iVar3 * 2;
    iVar3 = iVar3 + 1;
    *(short *)((int)local_38 + iVar8) = sVar4;
  } while (iVar3 < 8);
  local_28 = 0;
  FUN_0806069c((int *)(iVar6 + 4),local_38);
  FUN_0806069c((int *)(*local_24 + 4),(uint *)&DAT_0805be38);
  if ((*(uint *)(param_1 + 8) & 0xff) == 1) {
    FUN_08061b1c((int *)(*local_24 + 4),(short *)&DAT_0805be38);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
