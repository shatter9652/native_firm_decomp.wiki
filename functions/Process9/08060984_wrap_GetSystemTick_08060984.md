# `wrap_GetSystemTick_08060984`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08060984` |
| Size | `0xc` bytes |
| Kind | wrapper (single call) |
| Source | [`08060984_wrap_GetSystemTick_08060984.c`](../../../src/Process9/c/08060984_wrap_GetSystemTick_08060984.c) |

## Signature

```c
void wrap_GetSystemTick_08060984(undefined8 *param_1);
```

## Callers

- `0807a824 FUN_0807a824`
- `08037b60 FUN_08037b60`
- `08050390 FUN_08050390`
- `0802cd64 FUN_0802cd64`
- `08035d4c FUN_08035d4c`
- `08050434 FUN_08050434`
- `0805d22c FUN_0805d22c`
- `0807cd38 wrap_GetSystemTick_0807cd38`
- `0807cd74 wrap_GetSystemTick_0807cd74`
- `08052684 FUN_08052684`
- `080733c4 FUN_080733c4`
- `0807cd56 wrap_GetSystemTick_0807cd56`
- `0807a058 FUN_0807a058`
- `08073a08 FUN_08073a08`
- `0805c590 wrap_GetSystemTick`
- `0805d470 FUN_0805d470`
- `0803d55c FUN_0803d55c`
- `0807cdb0 wrap_GetSystemTick_0807cdb0`
- `080734ec FUN_080734ec`
- `08073744 FUN_08073744`
- `0804f0e0 FUN_0804f0e0`
- `0803e390 FUN_0803e390`
- `0807cd92 wrap_GetSystemTick_0807cd92`

## Callees

- `0805b468 svc_GetSystemTick`

## Decompiled body

```c
void wrap_GetSystemTick_08060984(undefined8 *param_1)

{
  undefined8 uVar1;
  
  uVar1 = svc_GetSystemTick();
  *param_1 = uVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
