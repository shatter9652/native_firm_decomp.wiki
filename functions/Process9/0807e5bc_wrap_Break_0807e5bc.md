# `wrap_Break_0807e5bc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807e5bc` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`0807e5bc_wrap_Break_0807e5bc.c`](../../../src/Process9/c/0807e5bc_wrap_Break_0807e5bc.c) |

## Signature

```c
void wrap_Break_0807e5bc(int param_1,int param_2);
```

## Callers

- `0805a028 FUN_0805a028`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Referenced data

- `0807e5d4 undefined4`
- `08094e60 undefined4`
- `08094e64 undefined4`

## Decompiled body

```c
void wrap_Break_0807e5bc(int param_1,int param_2)

{
  int iVar1;
  
  if (param_1 == 0 && param_2 == 0) {
    wrap_Break_08061bfc();
  }
  iVar1 = DAT_0807e5d4;
  *(int *)(DAT_0807e5d4 + 8) = param_1;
  *(int *)(iVar1 + 0xc) = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
