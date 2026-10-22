# `DuplicateHandle`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00103d48` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00103d48_DuplicateHandle.c`](../../../src/pm/c/00103d48_DuplicateHandle.c) |

## Signature

```c
void nn::svc::DuplicateHandle(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0010594c FUN_0010594c`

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
