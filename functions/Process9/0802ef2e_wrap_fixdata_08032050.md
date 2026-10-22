# `wrap_fixdata_08032050`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ef2e` |
| Size | `0x8` bytes |
| Kind | wrapper (single call) |
| Source | [`0802ef2e_wrap_fixdata_08032050.c`](../../../src/Process9/c/0802ef2e_wrap_fixdata_08032050.c) |

## Signature

```c
void wrap_fixdata_08032050(int *param_1,uint *param_2,int param_3,int param_4);
```

## Callers

- `0802d1dc FUN_0802d1dc`
- `0805faa4 FUN_0805faa4`

## Callees

- `08032050 ref_fixdata_08032050`

## Decompiled body

```c
void wrap_fixdata_08032050(int *param_1,uint *param_2,int param_3,int param_4)

{
  ref_fixdata_08032050(param_1,param_2,param_3,param_4);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
