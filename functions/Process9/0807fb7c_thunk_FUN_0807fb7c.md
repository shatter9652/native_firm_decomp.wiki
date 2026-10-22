# `thunk_FUN_0807fb7c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807fb7c` |
| Size | `0x2` bytes |
| Kind | thunk |
| Source | [`0807fb7c_thunk_FUN_0807fb7c.c`](../../../src/Process9/c/0807fb7c_thunk_FUN_0807fb7c.c) |

## Signature

```c
undefined4 thunk_FUN_0807fb7c(char *param_1,int param_2);
```

## Callers

- `0805169e FUN_0805169e`
- `080516c8 FUN_080516c8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 thunk_FUN_0807fb7c(char *param_1,int param_2)

{
  char cVar1;
  bool bVar2;
  
  do {
    bVar2 = param_2 == 0;
    param_2 = param_2 + -1;
    if (bVar2) {
      return 1;
    }
    cVar1 = *param_1;
    param_1 = param_1 + 1;
  } while (cVar1 == ' ');
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
