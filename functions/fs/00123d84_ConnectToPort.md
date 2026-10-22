# `ConnectToPort`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00123d84` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00123d84_ConnectToPort.c`](../../../src/fs/c/00123d84_ConnectToPort.c) |

## Signature

```c
void nn::svc::ConnectToPort(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `001235d8 FUN_001235d8`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x2d`

## Decompiled body

```c
void nn::svc::ConnectToPort(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(ConnectToPort);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
