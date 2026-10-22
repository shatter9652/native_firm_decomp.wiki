# `wrap_Break`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00105430` |
| Size | `0x5c` bytes |
| Kind | wrapper (single call) |
| Source | [`00105430_wrap_Break.c`](../../../src/pm/c/00105430_wrap_Break.c) |

## Signature

```c
undefined4 * wrap_Break(undefined4 *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `001037e4 Break`

## Referenced data

- `0010548c undefined4`

## Decompiled body

```c
undefined4 * wrap_Break(undefined4 *param_1)

{
  undefined4 *puVar1;
  undefined4 *puVar2;
  
  *param_1 = DAT_0010548c;
  if (param_1[3] != 0) {
    nn::svc::Break();
  }
  if (param_1[4] != 0) {
    nn::svc::Break();
  }
  puVar1 = (undefined4 *)param_1[4];
  if (puVar1 != (undefined4 *)0x0) {
    do {
      puVar2 = (undefined4 *)puVar1[1];
      puVar1[1] = 0;
      *puVar1 = 0;
      puVar1 = puVar2;
    } while (puVar2 != (undefined4 *)0x0);
    param_1[4] = 0;
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
