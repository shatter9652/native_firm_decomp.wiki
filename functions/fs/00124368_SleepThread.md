# `SleepThread`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00124368` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`00124368_SleepThread.c`](../../../src/fs/c/00124368_SleepThread.c) |

## Signature

```c
undefined4 nn::svc::SleepThread(undefined4 param_1);
```

## Callers

- `00132c90 FUN_00132c90`
- `001323f0 FUN_001323f0`
- `001235d8 FUN_001235d8`
- `00133c38 FUN_00133c38`
- `00133398 FUN_00133398`
- `0012f1f0 wrap_SleepThread`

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
