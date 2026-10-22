# `SleepThread`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00102824` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`00102824_SleepThread.c`](../../../src/pxi/c/00102824_SleepThread.c) |

## Signature

```c
undefined4 nn::svc::SleepThread(undefined4 param_1);
```

## Callers

- `0010253c FUN_0010253c`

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
