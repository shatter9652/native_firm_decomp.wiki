# `ReplyAndReceive`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00100500` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00100500_ReplyAndReceive.c`](../../../src/pm/c/00100500_ReplyAndReceive.c) |

## Signature

```c
void nn::svc::ReplyAndReceive(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100084 ref_pm_app`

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
