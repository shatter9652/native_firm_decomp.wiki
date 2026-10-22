# `ReplyAndReceive`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00123de4` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00123de4_ReplyAndReceive.c`](../../../src/fs/c/00123de4_ReplyAndReceive.c) |

## Signature

```c
void nn::svc::ReplyAndReceive(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `001238b0 FUN_001238b0`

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
