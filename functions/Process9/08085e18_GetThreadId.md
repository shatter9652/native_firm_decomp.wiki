# `GetThreadId`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085e18` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`08085e18_GetThreadId.c`](../../../src/Process9/c/08085e18_GetThreadId.c) |

## Signature

```c
void nn::svc::GetThreadId(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `08034ce8 wrap_GetThreadId`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x37`

## Decompiled body

```c
void nn::svc::GetThreadId(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(GetThreadId);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
