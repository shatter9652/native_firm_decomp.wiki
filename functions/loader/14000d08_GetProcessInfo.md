# `GetProcessInfo`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000d08` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`14000d08_GetProcessInfo.c`](../../../src/loader/c/14000d08_GetProcessInfo.c) |

## Signature

```c
void nn::svc::GetProcessInfo(undefined4 *param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `14000a08 FUN_14000a08`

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
