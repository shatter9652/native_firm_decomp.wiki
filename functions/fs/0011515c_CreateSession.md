# `CreateSession`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011515c` |
| Size | `0x20` bytes |
| Kind | leaf |
| Source | [`0011515c_CreateSession.c`](../../../src/fs/c/0011515c_CreateSession.c) |

## Signature

```c
void nn::svc::CreateSession(undefined4 *param_1,undefined4 *param_2,undefined4 param_3);
```

## Callers

- `00114d10 FUN_00114d10`
- `0012e2f8 FUN_0012e2f8`
- `0012e764 FUN_0012e764`
- `001276cc FUN_001276cc`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x49`

## Decompiled body

```c
void nn::svc::CreateSession(undefined4 *param_1,undefined4 *param_2,undefined4 param_3)

{
  software_interrupt(CreateSession);
  *param_1 = param_2;
  *param_2 = param_3;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
