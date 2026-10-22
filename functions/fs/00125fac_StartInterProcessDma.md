# `StartInterProcessDma`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00125fac` |
| Size | `0x28` bytes |
| Kind | leaf |
| Source | [`00125fac_StartInterProcessDma.c`](../../../src/fs/c/00125fac_StartInterProcessDma.c) |

## Signature

```c
undefined4 nn::svc::StartInterProcessDma(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `00126364 FUN_00126364`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x55`

## Decompiled body

```c
undefined4
nn::svc::StartInterProcessDma
          (undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
          undefined4 param_5)

{
  software_interrupt(StartInterProcessDma);
  *param_1 = param_2;
  return param_5;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
