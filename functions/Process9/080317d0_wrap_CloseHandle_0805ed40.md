# `wrap_CloseHandle_0805ed40`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080317d0` |
| Size | `0x34` bytes |
| Kind | wrapper (single call) |
| Source | [`080317d0_wrap_CloseHandle_0805ed40.c`](../../../src/Process9/c/080317d0_wrap_CloseHandle_0805ed40.c) |

## Signature

```c
void wrap_CloseHandle_0805ed40(int param_1);
```

## Callers

- `0802f7ec FUN_0802f7ec`
- `0802f660 FUN_0802f660`

## Callees

- `0805ed40 wrap_CloseHandle_0805ed40_0805ed40`

## Referenced data

- `08031804 undefined4`
- `080ec180 undefined4`
- `080ec188 undefined4`
- `080ec184 undefined4`
- `080ec18c undefined4`

## Decompiled body

```c
void wrap_CloseHandle_0805ed40(int param_1)

{
  int *piVar1;
  int iVar2;
  
  iVar2 = 0;
  while ((piVar1 = (int *)(iVar2 * 8 + DAT_08031804), piVar1[1] != 1 ||
         (piVar1 != *(int **)(param_1 + 0x2ec)))) {
    iVar2 = iVar2 + 1;
    if (0x1a < iVar2) {
      return;
    }
  }
  *(undefined4 *)(iVar2 * 8 + DAT_08031804 + 4) = 0;
  wrap_CloseHandle_0805ed40_0805ed40(piVar1);
  *(undefined4 *)(param_1 + 0x2ec) = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
