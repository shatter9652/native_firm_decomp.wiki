# `ReplyAndReceive`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000480` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`14000480_ReplyAndReceive.c`](../../../src/loader/c/14000480_ReplyAndReceive.c) |

## Signature

```c
void nn::svc::ReplyAndReceive(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `14000054 ref_Loader`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x4f`

## Decompiled body

```c
void nn::svc::ReplyAndReceive(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(ReplyAndReceive);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
