# `DuplicateHandle`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00125f64` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00125f64_DuplicateHandle.c`](../../../src/fs/c/00125f64_DuplicateHandle.c) |

## Signature

```c
void nn::svc::DuplicateHandle(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0013149c FUN_0013149c`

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
