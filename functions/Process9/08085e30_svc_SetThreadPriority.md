# `svc_SetThreadPriority`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085e30` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085e30_svc_SetThreadPriority.c`](../../../src/Process9/c/08085e30_svc_SetThreadPriority.c) |

## Signature

```c
void svc_SetThreadPriority(void);
```

## Callers

- `0805b510 FUN_0805b510`
- `0803ac82 FUN_0803ac82`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0xc`

## Decompiled body

```c
void svc_SetThreadPriority(void)

{
  software_interrupt(SetThreadPriority);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
