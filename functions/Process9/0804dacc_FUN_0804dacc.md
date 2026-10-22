# `FUN_0804dacc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804dacc` |
| Size | `0x3a` bytes |
| Kind | regular |
| Source | [`0804dacc_FUN_0804dacc.c`](../../../src/Process9/c/0804dacc_FUN_0804dacc.c) |

## Signature

```c
void FUN_0804dacc(int param_1,char param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `080584ec FUN_080584ec`
- `080560c4 FUN_080560c4`

## Decompiled body

```c
void FUN_0804dacc(int param_1,char param_2)

{
  bool bVar1;
  undefined4 *puVar2;
  undefined4 *puVar3;
  undefined4 local_18;
  
  puVar3 = (undefined4 *)(param_1 + 8);
  do {
    puVar2 = (undefined4 *)FUN_080584ec();
    *puVar2 = puVar3;
    puVar2[1] = 0;
    local_18._2_2_ = (undefined2)((uint)*puVar3 >> 0x10);
    local_18._0_2_ = CONCAT11(param_2,1);
    if (param_2 == '\0') {
      local_18 = CONCAT13((char)((uint)*puVar3 >> 0x18),0x10001);
    }
    bVar1 = FUN_080560c4(0,local_18,puVar3);
  } while (bVar1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
