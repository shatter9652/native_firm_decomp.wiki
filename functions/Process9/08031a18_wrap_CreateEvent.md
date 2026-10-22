# `wrap_CreateEvent`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08031a18` |
| Size | `0x24` bytes |
| Kind | wrapper (single call) |
| Source | [`08031a18_wrap_CreateEvent.c`](../../../src/Process9/c/08031a18_wrap_CreateEvent.c) |

## Signature

```c
int wrap_CreateEvent(int *param_1,undefined4 param_2);
```

## Callers

- `08031480 FUN_08031480`

## Callees

- `0805d96c CreateEvent`

## Referenced data

- `08031a3c undefined4`

## Decompiled body

```c
int wrap_CreateEvent(int *param_1,undefined4 param_2)

{
  int iVar1;
  int local_10;
  
  local_10 = 0;
  iVar1 = DAT_08031a3c;
  if ((*param_1 == 0) && (iVar1 = nn::svc::CreateEvent(&local_10,param_2), -1 < iVar1)) {
    *param_1 = local_10;
    return 0;
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
