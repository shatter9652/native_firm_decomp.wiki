# `FlushProcessDataCache`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00125f7c` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`00125f7c_FlushProcessDataCache.c`](../../../src/fs/c/00125f7c_FlushProcessDataCache.c) |

## Signature

```c
void nn::svc::FlushProcessDataCache(void);
```

## Callers

- `0011d5d0 FUN_0011d5d0`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x54`

## Decompiled body

```c
void nn::svc::FlushProcessDataCache(void)

{
  software_interrupt(FlushProcessDataCache);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
