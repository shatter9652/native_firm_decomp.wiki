# `wrap_FlushProcessDataCache`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803d4ec` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`0803d4ec_wrap_FlushProcessDataCache.c`](../../../src/Process9/c/0803d4ec_wrap_FlushProcessDataCache.c) |

## Signature

```c
void wrap_FlushProcessDataCache(void);
```

## Callers

- `080584f8 FUN_080584f8`

## Callees

- `0805bd24 FlushProcessDataCache`

## Referenced data

- `0803d500 undefined4`
- `0808ef5c undefined4`

## Decompiled body

```c
void wrap_FlushProcessDataCache(void)

{
  nn::svc::FlushProcessDataCache();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
