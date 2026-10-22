# `wrap_A_journal_nn_08058d0c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08037c9a` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`08037c9a_wrap_A_journal_nn_08058d0c.c`](../../../src/Process9/c/08037c9a_wrap_A_journal_nn_08058d0c.c) |

## Signature

```c
undefined4 wrap_A_journal_nn_08058d0c(uint param_1,int *param_2,int *param_3,undefined4 param_4);
```

## Callers

- `08037d12 FUN_08037d12`
- `0802d4ec FUN_0802d4ec`

## Callees

- `08058d0c ref_A_journal_nn_08058d0c`

## Decompiled body

```c
undefined4 wrap_A_journal_nn_08058d0c(uint param_1,int *param_2,int *param_3,undefined4 param_4)

{
  ref_A_journal_nn_08058d0c(param_1,param_2,param_3,param_4);
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
