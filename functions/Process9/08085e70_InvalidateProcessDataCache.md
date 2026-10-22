# `InvalidateProcessDataCache`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085e70` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085e70_InvalidateProcessDataCache.c`](../../../src/Process9/c/08085e70_InvalidateProcessDataCache.c) |

## Signature

```c
void nn::svc::InvalidateProcessDataCache(void);
```

## Callers

- `080593d8 FUN_080593d8`
- `08081a54 FUN_08081a54`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x52`

## Decompiled body

```c
void nn::svc::InvalidateProcessDataCache(void)

{
  software_interrupt(InvalidateProcessDataCache);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
