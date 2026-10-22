# `svc_ClearEvent`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085e38` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085e38_svc_ClearEvent.c`](../../../src/Process9/c/08085e38_svc_ClearEvent.c) |

## Signature

```c
void svc_ClearEvent(void);
```

## Callers

- `080734ec FUN_080734ec`
- `08073ccc FUN_08073ccc`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x19`

## Decompiled body

```c
void svc_ClearEvent(void)

{
  software_interrupt(ClearEvent);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
