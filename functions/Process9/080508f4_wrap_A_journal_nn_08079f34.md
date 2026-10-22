# `wrap_A_journal_nn_08079f34`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080508f4` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`080508f4_wrap_A_journal_nn_08079f34.c`](../../../src/Process9/c/080508f4_wrap_A_journal_nn_08079f34.c) |

## Signature

```c
longlong wrap_A_journal_nn_08079f34(ushort *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0807907c FUN_0807907c`
- `080791fc FUN_080791fc`

## Callees

- `08079f34 ref_A_journal_nn_08079f34`

## Decompiled body

```c
longlong wrap_A_journal_nn_08079f34
                   (ushort *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  longlong lVar1;
  
  if (*param_1 != 0x2f) {
    return (ulonglong)(uint)*param_1 << 0x20;
  }
  lVar1 = ref_A_journal_nn_08079f34((int)(param_1 + 1),0x2f,param_3,param_4);
  return lVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
