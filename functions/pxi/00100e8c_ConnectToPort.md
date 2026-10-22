# `ConnectToPort`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00100e8c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00100e8c_ConnectToPort.c`](../../../src/pxi/c/00100e8c_ConnectToPort.c) |

## Signature

```c
void nn::svc::ConnectToPort(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0010253c FUN_0010253c`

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
