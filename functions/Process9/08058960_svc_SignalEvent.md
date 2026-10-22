# `svc_SignalEvent`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08058960` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08058960_svc_SignalEvent.c`](../../../src/Process9/c/08058960_svc_SignalEvent.c) |

## Signature

```c
void svc_SignalEvent(void);
```

## Callers

- `0805506a FUN_0805506a`
- `080608c4 FUN_080608c4`
- `0802d298 FUN_0802d298`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x18`

## Decompiled body

```c
void svc_SignalEvent(void)

{
  software_interrupt(SignalEvent);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
