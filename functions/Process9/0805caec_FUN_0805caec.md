# `FUN_0805caec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805caec` |
| Size | `0x36` bytes |
| Kind | regular |
| Source | [`0805caec_FUN_0805caec.c`](../../../src/Process9/c/0805caec_FUN_0805caec.c) |

## Signature

```c
void FUN_0805caec(int *param_1);
```

## Callers

- `080665e0 FUN_080665e0`
- `080782e0 FUN_080782e0`
- `08078480 FUN_08078480`
- `0807a824 FUN_0807a824`
- `08035d4c FUN_08035d4c`
- `08056734 FUN_08056734`
- `08050434 FUN_08050434`
- `08078148 FUN_08078148`
- `0804f308 FUN_0804f308`
- `0805d22c FUN_0805d22c`
- `08070864 FUN_08070864`
- `08052684 FUN_08052684`
- `080733c4 FUN_080733c4`
- `0807a058 FUN_0807a058`
- `08057c14 FUN_08057c14`
- `08073a08 FUN_08073a08`
- `0804fb68 FUN_0804fb68`
- `08050df0 FUN_08050df0`
- `08073744 FUN_08073744`
- `0804d778 FUN_0804d778`

## Callees

- `0805d538 FUN_0805d538`
- `0805b822 FUN_0805b822`

## Decompiled body

```c
void FUN_0805caec(int *param_1)

{
  int iVar1;
  int iVar2;
  
  iVar1 = FUN_0805d538();
  if (iVar1 != 0) {
    iVar2 = (**(code **)(*param_1 + 4))(param_1);
    if (iVar2 == 0) {
      FUN_0805b822(iVar1,2,param_1);
    }
    return;
  }
  do {
    iVar1 = (**(code **)(*param_1 + 4))(param_1);
  } while (iVar1 == 0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
