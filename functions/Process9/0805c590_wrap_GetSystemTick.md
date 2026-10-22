# `wrap_GetSystemTick`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805c590` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`0805c590_wrap_GetSystemTick.c`](../../../src/Process9/c/0805c590_wrap_GetSystemTick.c) |

## Signature

```c
void wrap_GetSystemTick(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0805c974 FUN_0805c974`
- `0805c3d0 FUN_0805c3d0`
- `08071354 FUN_08071354`
- `080720c4 FUN_080720c4`
- `0807173c FUN_0807173c`
- `08051530 FUN_08051530`
- `08071e78 FUN_08071e78`
- `080713a0 FUN_080713a0`
- `08031d34 FUN_08031d34`
- `08071b44 FUN_08071b44`
- `08071d28 FUN_08071d28`

## Callees

- `08060984 wrap_GetSystemTick_08060984`

## Decompiled body

```c
void wrap_GetSystemTick(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4
                       )

{
  undefined4 local_10;
  undefined4 local_c;
  
  local_10 = param_3;
  local_c = param_4;
  wrap_GetSystemTick_08060984((undefined8 *)&local_10);
  *param_1 = local_10;
  param_1[1] = local_c;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
