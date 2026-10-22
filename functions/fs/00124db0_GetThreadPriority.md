# `GetThreadPriority`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00124db0` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00124db0_GetThreadPriority.c`](../../../src/fs/c/00124db0_GetThreadPriority.c) |

## Signature

```c
void nn::svc::GetThreadPriority(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00124374 FUN_00124374`
- `0010f250 FUN_0010f250`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0xb`

## Decompiled body

```c
void nn::svc::GetThreadPriority(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(GetThreadPriority);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
