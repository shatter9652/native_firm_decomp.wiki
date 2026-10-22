# `OpenProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00100e6c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00100e6c_OpenProcess.c`](../../../src/pm/c/00100e6c_OpenProcess.c) |

## Signature

```c
void nn::svc::OpenProcess(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100524 SetResourceLimitValues`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x33`

## Decompiled body

```c
void nn::svc::OpenProcess(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(OpenProcess);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
