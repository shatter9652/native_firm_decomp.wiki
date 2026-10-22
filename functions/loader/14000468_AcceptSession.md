# `AcceptSession`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000468` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`14000468_AcceptSession.c`](../../../src/loader/c/14000468_AcceptSession.c) |

## Signature

```c
void nn::svc::AcceptSession(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `14000054 ref_Loader`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x4a`

## Decompiled body

```c
void nn::svc::AcceptSession(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(AcceptSession);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
