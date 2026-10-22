# `GetProcessId`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `0010241c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0010241c_GetProcessId.c`](../../../src/sm/c/0010241c_GetProcessId.c) |

## Signature

```c
void nn::svc::GetProcessId(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `001000a0 ref_srv_pm`
- `00102eec FUN_00102eec`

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
