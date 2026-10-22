# `wrap_CreateMutex`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803074c` |
| Size | `0x24` bytes |
| Kind | wrapper (single call) |
| Source | [`0803074c_wrap_CreateMutex.c`](../../../src/Process9/c/0803074c_wrap_CreateMutex.c) |

## Signature

```c
int wrap_CreateMutex(int *param_1,undefined4 param_2);
```

## Callers

- `0802f488 FUN_0802f488`

## Callees

- `080619d4 CreateMutex`

## Referenced data

- `08030770 undefined4`

## Decompiled body

```c
int wrap_CreateMutex(int *param_1,undefined4 param_2)

{
  int iVar1;
  int local_10;
  
  local_10 = 0;
  iVar1 = DAT_08030770;
  if ((*param_1 == 0) && (iVar1 = nn::svc::CreateMutex(&local_10,param_2), -1 < iVar1)) {
    *param_1 = local_10;
    return 0;
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
