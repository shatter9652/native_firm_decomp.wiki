# `ReleaseSemaphore`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00101f1c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00101f1c_ReleaseSemaphore.c`](../../../src/sm/c/00101f1c_ReleaseSemaphore.c) |

## Signature

```c
void nn::svc::ReleaseSemaphore(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00101994 FUN_00101994`
- `00102b78 FUN_00102b78`
- `00102280 FUN_00102280`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x16`

## Decompiled body

```c
void nn::svc::ReleaseSemaphore(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(ReleaseSemaphore);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
