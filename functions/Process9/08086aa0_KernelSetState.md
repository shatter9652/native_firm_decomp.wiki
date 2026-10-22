# `KernelSetState`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08086aa0` |
| Size | `0x34` bytes |
| Kind | leaf |
| Source | [`08086aa0_KernelSetState.c`](../../../src/Process9/c/08086aa0_KernelSetState.c) |

## Signature

```c
char nn::svc::KernelSetState(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x7c`

## Decompiled body

```c
char nn::svc::KernelSetState(int param_1)

{
  char cVar1;
  
  cVar1 = *(char *)(param_1 + 8);
  if (cVar1 == '\x03') {
    cVar1 = '\x02';
    software_interrupt(KernelSetState);
  }
  *(undefined1 *)(param_1 + 8) = 0;
  return cVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
