# `CreateProcess`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000ed8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`14000ed8_CreateProcess.c`](../../../src/loader/c/14000ed8_CreateProcess.c) |

## Signature

```c
void nn::svc::CreateProcess(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `140022b8 FUN_140022b8`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x75`

## Decompiled body

```c
void nn::svc::CreateProcess(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateProcess);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
