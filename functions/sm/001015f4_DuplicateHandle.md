# `DuplicateHandle`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `001015f4` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`001015f4_DuplicateHandle.c`](../../../src/sm/c/001015f4_DuplicateHandle.c) |

## Signature

```c
void nn::svc::DuplicateHandle(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00103e64 FUN_00103e64`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x27`

## Decompiled body

```c
void nn::svc::DuplicateHandle(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(DuplicateHandle);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
