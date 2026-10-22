# `wrap_GetSystemTick_08072678`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08072678` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`08072678_wrap_GetSystemTick_08072678.c`](../../../src/Process9/c/08072678_wrap_GetSystemTick_08072678.c) |

## Signature

```c
undefined4 wrap_GetSystemTick_08072678(int param_1);
```

## Callers

- `08076370 FUN_08076370`

## Callees

- `0805b468 svc_GetSystemTick`

## Referenced data

- `08072694 undefined4`
- `08094e81 undefined1`

## Decompiled body

```c
undefined4 wrap_GetSystemTick_08072678(int param_1)

{
  undefined8 uVar1;
  
  *DAT_08072694 = 1;
  *(undefined1 *)(param_1 + 0x10) = 1;
  *(undefined4 *)(param_1 + 0x34) = 0;
  uVar1 = svc_GetSystemTick();
  *(undefined8 *)(param_1 + 0x48) = uVar1;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
