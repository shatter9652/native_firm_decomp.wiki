# `svc_GetSystemTick`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805b468` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`0805b468_svc_GetSystemTick.c`](../../../src/Process9/c/0805b468_svc_GetSystemTick.c) |

## Signature

```c
void svc_GetSystemTick(void);
```

## Callers

- `0803d750 FUN_0803d750`
- `08072678 wrap_GetSystemTick_08072678`
- `08060984 wrap_GetSystemTick_08060984`
- `0806a0ac FUN_0806a0ac`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x28`

## Decompiled body

```c
void svc_GetSystemTick(void)

{
  software_interrupt(GetSystemTick);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
