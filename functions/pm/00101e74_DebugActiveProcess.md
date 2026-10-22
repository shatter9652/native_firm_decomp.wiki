# `DebugActiveProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00101e74` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00101e74_DebugActiveProcess.c`](../../../src/pm/c/00101e74_DebugActiveProcess.c) |

## Signature

```c
void nn::svc::DebugActiveProcess(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00104b90 TerminateProcess`
- `0010167c TerminateProcess`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x60`

## Decompiled body

```c
void nn::svc::DebugActiveProcess(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(DebugActiveProcess);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
