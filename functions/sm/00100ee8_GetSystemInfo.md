# `GetSystemInfo`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00100ee8` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`00100ee8_GetSystemInfo.c`](../../../src/sm/c/00100ee8_GetSystemInfo.c) |

## Signature

```c
void nn::svc::GetSystemInfo(undefined4 *param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `00100afc FUN_00100afc`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x2a`

## Decompiled body

```c
void nn::svc::GetSystemInfo(undefined4 *param_1,undefined4 param_2,undefined4 param_3)

{
  software_interrupt(GetSystemInfo);
  *param_1 = param_2;
  param_1[1] = param_3;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
