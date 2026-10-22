# `SleepThread`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000bb8` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`14000bb8_SleepThread.c`](../../../src/loader/c/14000bb8_SleepThread.c) |

## Signature

```c
undefined4 nn::svc::SleepThread(undefined4 param_1);
```

## Callers

- `14001994 FUN_14001994`
- `140011f0 FUN_140011f0`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0xa`

## Decompiled body

```c
undefined4 nn::svc::SleepThread(undefined4 param_1)

{
  software_interrupt(SleepThread);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
