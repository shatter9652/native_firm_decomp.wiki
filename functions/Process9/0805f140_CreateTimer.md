# `CreateTimer`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805f140` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0805f140_CreateTimer.c`](../../../src/Process9/c/0805f140_CreateTimer.c) |

## Signature

```c
void nn::svc::CreateTimer(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `080319f0 wrap_CreateTimer`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x1a`

## Decompiled body

```c
void nn::svc::CreateTimer(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateTimer);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
