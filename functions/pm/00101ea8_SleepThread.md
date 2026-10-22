# `SleepThread`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00101ea8` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`00101ea8_SleepThread.c`](../../../src/pm/c/00101ea8_SleepThread.c) |

## Signature

```c
undefined4 nn::svc::SleepThread(undefined4 param_1);
```

## Callers

- `0010117c FUN_0010117c`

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
