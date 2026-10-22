# `svc_GetSystemTick`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00125f9c` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`00125f9c_svc_GetSystemTick.c`](../../../src/fs/c/00125f9c_svc_GetSystemTick.c) |

## Signature

```c
void svc_GetSystemTick(void);
```

## Callers

- `00110bfc ref_0123456789012345678901234567`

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
