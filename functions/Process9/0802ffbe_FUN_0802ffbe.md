# `FUN_0802ffbe`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ffbe` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`0802ffbe_FUN_0802ffbe.c`](../../../src/Process9/c/0802ffbe_FUN_0802ffbe.c) |

## Signature

```c
void FUN_0802ffbe(int *param_1,int param_2);
```

## Callers

- `0802e0f2 FUN_0802e0f2`
- `0802e0bc FUN_0802e0bc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0802ffbe(int *param_1,int param_2)

{
  int iVar1;
  int iVar2;
  int iVar3;
  
  iVar1 = *param_1;
  iVar3 = *param_1;
  while( true ) {
    iVar2 = iVar1;
    if (iVar2 == 0) {
      return;
    }
    if (iVar2 == param_2) break;
    iVar1 = *(int *)(iVar2 + 0xc);
    iVar3 = iVar2;
  }
  if (iVar2 == iVar3) {
    *param_1 = *(int *)(iVar2 + 0xc);
    return;
  }
  *(undefined4 *)(iVar3 + 0xc) = *(undefined4 *)(iVar2 + 0xc);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
