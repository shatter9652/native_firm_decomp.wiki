# `ref_Nintendo_3DS`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803220c` |
| Size | `0x22` bytes |
| Kind | regular |
| Source | [`0803220c_ref_Nintendo_3DS.c`](../../../src/Process9/c/0803220c_ref_Nintendo_3DS.c) |

## Signature

```c
void ref_Nintendo_3DS(undefined4 param_1,int *param_2,undefined4 param_3,int *param_4);
```

## Callers

- `08030dd8 FUN_08030dd8`
- `08075788 FUN_08075788`

## Callees

- `0805fa94 FUN_0805fa94`
- `08061b1c FUN_08061b1c`
- `08061238 FUN_08061238`
- `08061b48 FUN_08061b48`

## Referenced strings

```
0808f080 "/Nintendo 3DS"
```

## Referenced data

- `08032230 undefined4`

## Decompiled body

```c
void ref_Nintendo_3DS(undefined4 param_1,int *param_2,undefined4 param_3,int *param_4)

{
  undefined *puVar1;
  undefined4 extraout_r2;
  undefined4 extraout_r3;
  int *local_10;
  
  local_10 = param_4;
  FUN_08061b48(&local_10,param_2);
  FUN_08061b1c((int *)(*local_10 + 4),DAT_08032230);
  puVar1 = FUN_08061238();
  FUN_0805fa94((int)puVar1,param_2,extraout_r2,extraout_r3);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
