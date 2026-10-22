# `wrap_CreateTimer`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080319f0` |
| Size | `0x24` bytes |
| Kind | wrapper (single call) |
| Source | [`080319f0_wrap_CreateTimer.c`](../../../src/Process9/c/080319f0_wrap_CreateTimer.c) |

## Signature

```c
int wrap_CreateTimer(int *param_1,undefined4 param_2);
```

## Callers

- `080314aa FUN_080314aa`

## Callees

- `0805f140 CreateTimer`

## Referenced data

- `08031a14 undefined4`

## Decompiled body

```c
int wrap_CreateTimer(int *param_1,undefined4 param_2)

{
  int iVar1;
  int local_10;
  
  local_10 = 0;
  iVar1 = DAT_08031a14;
  if ((*param_1 == 0) && (iVar1 = nn::svc::CreateTimer(&local_10,param_2), -1 < iVar1)) {
    *param_1 = local_10;
    return 0;
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
