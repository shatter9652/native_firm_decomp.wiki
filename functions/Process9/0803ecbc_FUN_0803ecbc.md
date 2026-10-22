# `FUN_0803ecbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803ecbc` |
| Size | `0x42` bytes |
| Kind | regular |
| Source | [`0803ecbc_FUN_0803ecbc.c`](../../../src/Process9/c/0803ecbc_FUN_0803ecbc.c) |

## Signature

```c
void FUN_0803ecbc(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0803e704 FUN_0803e704`

## Callees

- `08061c06 FUN_08061c06`
- `0803ed04 FUN_0803ed04`
- `08061be0 FUN_08061be0`

## Referenced data

- `0803ed00 undefined4`
- `080de308 undefined4`
- `080de2c8 undefined4`
- `080de2cc undefined4`

## Decompiled body

```c
void FUN_0803ecbc(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 *puVar1;
  byte bVar2;
  int iVar3;
  int iVar4;
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_08061be0(&uStack_18,DAT_0803ed00);
  puVar1 = DAT_0803ed00;
  iVar4 = 0;
  do {
    bVar2 = FUN_0803ed04(param_1,iVar4);
    if (bVar2 != 0) {
      iVar3 = puVar1[iVar4 * 2 + -0x10];
      puVar1[iVar4 * 2 + -0x10] = iVar3 + -1;
      if ((iVar3 + -1 == 0) && ((code *)puVar1[iVar4 * 2 + -0xf] != (code *)0x0)) {
        (*(code *)puVar1[iVar4 * 2 + -0xf])(0);
      }
    }
    iVar4 = iVar4 + 1;
  } while (iVar4 < 8);
  FUN_08061c06(&uStack_18);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
