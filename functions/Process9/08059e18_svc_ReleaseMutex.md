# `svc_ReleaseMutex`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08059e18` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08059e18_svc_ReleaseMutex.c`](../../../src/Process9/c/08059e18_svc_ReleaseMutex.c) |

## Signature

```c
void svc_ReleaseMutex(void);
```

## Callers

- `080583cc FUN_080583cc`
- `08061918 FUN_08061918`
- `080616fe FUN_080616fe`
- `08050168 FUN_08050168`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x14`

## Decompiled body

```c
void svc_ReleaseMutex(void)

{
  software_interrupt(ReleaseMutex);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
