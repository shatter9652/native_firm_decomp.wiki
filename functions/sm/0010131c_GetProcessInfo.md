# `GetProcessInfo`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `0010131c` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`0010131c_GetProcessInfo.c`](../../../src/sm/c/0010131c_GetProcessInfo.c) |

## Signature

```c
void nn::svc::GetProcessInfo(undefined4 *param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `00100a40 FUN_00100a40`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x2b`

## Decompiled body

```c
void nn::svc::GetProcessInfo(undefined4 *param_1,undefined4 param_2,undefined4 param_3)

{
  software_interrupt(GetProcessInfo);
  *param_1 = param_2;
  param_1[1] = param_3;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
