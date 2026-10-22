# `svc_SetThreadPriority`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00125fa4` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`00125fa4_svc_SetThreadPriority.c`](../../../src/fs/c/00125fa4_svc_SetThreadPriority.c) |

## Signature

```c
void svc_SetThreadPriority(void);
```

## Callers

- `00118894 FUN_00118894`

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
