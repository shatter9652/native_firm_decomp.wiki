# `GetThreadId`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0012323c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0012323c_GetThreadId.c`](../../../src/fs/c/0012323c_GetThreadId.c) |

## Signature

```c
void nn::svc::GetThreadId(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00122ad0 ref_fs_USER`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x37`

## Decompiled body

```c
void nn::svc::GetThreadId(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(GetThreadId);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
