# `GetThreadPriority`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080609b0` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`080609b0_GetThreadPriority.c`](../../../src/Process9/c/080609b0_GetThreadPriority.c) |

## Signature

```c
void nn::svc::GetThreadPriority(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0808cd80 FUN_0808cd80`
- `08029200 ref_shared2_0000`
- `080515ac FUN_080515ac`
- `0805c760 FUN_0805c760`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0xb`

## Decompiled body

```c
void nn::svc::GetThreadPriority(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(GetThreadPriority);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
