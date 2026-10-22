# `CreateThread`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00100ebc` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`00100ebc_CreateThread.c`](../../../src/pxi/c/00100ebc_CreateThread.c) |

## Signature

```c
undefined4 nn::svc::CreateThread(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `0010243c wrap_CreateThread`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x8`

## Decompiled body

```c
undefined4
nn::svc::CreateThread
          (undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
          undefined4 param_5)

{
  software_interrupt(CreateThread);
  *param_1 = param_2;
  return param_5;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
