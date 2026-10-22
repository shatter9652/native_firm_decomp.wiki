# `GetProcessId`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `0010388c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0010388c_GetProcessId.c`](../../../src/pm/c/0010388c_GetProcessId.c) |

## Signature

```c
void nn::svc::GetProcessId(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00102054 SetResourceLimitValues`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x35`

## Decompiled body

```c
void nn::svc::GetProcessId(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(GetProcessId);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
