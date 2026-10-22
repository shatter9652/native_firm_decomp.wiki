# `DuplicateHandle`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085e40` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`08085e40_DuplicateHandle.c`](../../../src/Process9/c/08085e40_DuplicateHandle.c) |

## Signature

```c
void nn::svc::DuplicateHandle(undefined4 *param_1,undefined4 param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x27`

## Decompiled body

```c
void nn::svc::DuplicateHandle(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(DuplicateHandle);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
