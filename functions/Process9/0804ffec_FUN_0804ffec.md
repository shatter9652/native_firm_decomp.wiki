# `FUN_0804ffec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804ffec` |
| Size | `0x44` bytes |
| Kind | regular |
| Source | [`0804ffec_FUN_0804ffec.c`](../../../src/Process9/c/0804ffec_FUN_0804ffec.c) |

## Signature

```c
void FUN_0804ffec(byte *param_1);
```

## Callers

- `0803c148 FUN_0803c148`
- `0803c1c4 FUN_0803c1c4`
- `0805bba8 FUN_0805bba8`
- `0803c300 FUN_0803c300`
- `08052ff4 FUN_08052ff4`
- `0803c184 FUN_0803c184`
- `0803c12e FUN_0803c12e`

## Callees

- `08053d3c FUN_08053d3c`
- `0807fab4 FUN_0807fab4`
- `080518a8 FUN_080518a8`
- `08054324 FUN_08054324`
- `08059598 FUN_08059598`
- `080595c4 FUN_080595c4`
- `0805be68 FUN_0805be68`

## Decompiled body

```c
void FUN_0804ffec(byte *param_1)

{
  int iVar1;
  
  FUN_0807fab4();
  iVar1 = FUN_08053d3c(*(int *)(param_1 + 4));
  if (iVar1 != 0) {
    FUN_08059598((int)param_1,2000);
    FUN_08054324(param_1);
    FUN_080595c4((int)param_1);
  }
  if (*(int *)(*(int *)(param_1 + 4) + 0x3c) != 0) {
    FUN_0805be68(param_1);
  }
  FUN_080518a8((uint)*param_1,0x200);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
