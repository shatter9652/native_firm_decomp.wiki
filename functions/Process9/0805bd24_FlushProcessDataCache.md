# `FlushProcessDataCache`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805bd24` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`0805bd24_FlushProcessDataCache.c`](../../../src/Process9/c/0805bd24_FlushProcessDataCache.c) |

## Signature

```c
void nn::svc::FlushProcessDataCache(void);
```

## Callers

- `08081a94 FUN_08081a94`
- `0804dbec FUN_0804dbec`
- `0803d4ec wrap_FlushProcessDataCache`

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
