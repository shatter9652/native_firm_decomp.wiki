# `QueryMemory`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000b88` |
| Size | `0x30` bytes |
| Kind | leaf |
| Source | [`14000b88_QueryMemory.c`](../../../src/loader/c/14000b88_QueryMemory.c) |

## Signature

```c
void nn::svc::QueryMemory(undefined4 *param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `14000a2c wrap_QueryMemory`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x2`

## Decompiled body

```c
void nn::svc::QueryMemory
               (undefined4 *param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 unaff_r4;
  undefined4 unaff_r5;
  
  software_interrupt(QueryMemory);
  *param_1 = param_2;
  param_1[1] = param_3;
  param_1[2] = param_4;
  param_1[3] = unaff_r4;
  *param_2 = unaff_r5;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
