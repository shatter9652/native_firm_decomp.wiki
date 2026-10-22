# `CreateEvent`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805d96c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0805d96c_CreateEvent.c`](../../../src/Process9/c/0805d96c_CreateEvent.c) |

## Signature

```c
void nn::svc::CreateEvent(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0802971c FUN_0802971c`
- `0802966c FUN_0802966c`
- `0802a4b0 FUN_0802a4b0`
- `080854c8 FUN_080854c8`
- `0802a3a0 FUN_0802a3a0`
- `0808cebc FUN_0808cebc`
- `08031a18 wrap_CreateEvent`
- `080289e0 FUN_080289e0`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x17`

## Decompiled body

```c
void nn::svc::CreateEvent(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateEvent);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
