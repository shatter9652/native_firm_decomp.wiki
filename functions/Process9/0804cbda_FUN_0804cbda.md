# `FUN_0804cbda`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804cbda` |
| Size | `0x26` bytes |
| Kind | leaf |
| Source | [`0804cbda_FUN_0804cbda.c`](../../../src/Process9/c/0804cbda_FUN_0804cbda.c) |

## Signature

```c
void FUN_0804cbda(int param_1,char param_2,int *param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `0808cebc FUN_0808cebc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0804cbda(int param_1,char param_2,int *param_3,undefined4 param_4,undefined4 param_5)

{
  *(undefined4 *)(param_1 + 8) = param_4;
  *(undefined4 *)(param_1 + 0xc) = param_5;
  *(undefined1 *)(param_1 + 0x10) = 0;
  *(char *)(param_1 + 0x11) = param_2;
  *(int *)(*param_3 + param_2 * 4) = param_1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
