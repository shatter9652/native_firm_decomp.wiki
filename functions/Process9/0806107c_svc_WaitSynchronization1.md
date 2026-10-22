# `svc_WaitSynchronization1`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806107c` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`0806107c_svc_WaitSynchronization1.c`](../../../src/Process9/c/0806107c_svc_WaitSynchronization1.c) |

## Signature

```c
void svc_WaitSynchronization1(void);
```

## Callers

- `08056138 FUN_08056138`
- `080616e6 FUN_080616e6`
- `0806151a wrap_WaitSynchronization1`
- `08033fd4 FUN_08033fd4`
- `0802ab90 FUN_0802ab90`
- `08056fcc FUN_08056fcc`
- `0804fae4 FUN_0804fae4`
- `0803df2a FUN_0803df2a`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x24`

## Decompiled body

```c
void svc_WaitSynchronization1(void)

{
  software_interrupt(WaitSynchronization1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
