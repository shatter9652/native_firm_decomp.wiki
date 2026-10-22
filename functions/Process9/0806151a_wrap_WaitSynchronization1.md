# `wrap_WaitSynchronization1`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806151a` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`0806151a_wrap_WaitSynchronization1.c`](../../../src/Process9/c/0806151a_wrap_WaitSynchronization1.c) |

## Signature

```c
void wrap_WaitSynchronization1(void);
```

## Callers

- `0806192a FUN_0806192a`
- `080583f0 FUN_080583f0`
- `0807fa90 FUN_0807fa90`
- `0807fab4 FUN_0807fab4`
- `08057b50 FUN_08057b50`
- `0802c51c FUN_0802c51c`
- `0802ec94 FUN_0802ec94`

## Callees

- `0806107c svc_WaitSynchronization1`

## Decompiled body

```c
void wrap_WaitSynchronization1(void)

{
  svc_WaitSynchronization1();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
