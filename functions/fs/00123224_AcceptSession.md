# `AcceptSession`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00123224` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00123224_AcceptSession.c`](../../../src/fs/c/00123224_AcceptSession.c) |

## Signature

```c
void nn::svc::AcceptSession(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00122ad0 ref_fs_USER`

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
