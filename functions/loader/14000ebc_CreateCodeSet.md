# `CreateCodeSet`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000ebc` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`14000ebc_CreateCodeSet.c`](../../../src/loader/c/14000ebc_CreateCodeSet.c) |

## Signature

```c
undefined4 nn::svc::CreateCodeSet(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `140022b8 FUN_140022b8`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x73`

## Decompiled body

```c
undefined4
nn::svc::CreateCodeSet
          (undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
          undefined4 param_5)

{
  software_interrupt(CreateCodeSet);
  *param_1 = param_2;
  return param_5;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
