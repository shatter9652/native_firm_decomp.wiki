# `FUN_0802bdbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802bdbc` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`0802bdbc_FUN_0802bdbc.c`](../../../src/Process9/c/0802bdbc_FUN_0802bdbc.c) |

## Signature

```c
int FUN_0802bdbc(int param_1);
```

## Callers

- `0805c824 FUN_0805c824`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_0802bdbc(int param_1)

{
  uint uVar1;
  
  uVar1 = (uint)*(byte *)(param_1 + 0x10);
  if (uVar1 == 0) {
    return -1;
  }
  if (uVar1 != 1) {
    return *(byte *)(param_1 + 0x11) + uVar1 + 1;
  }
  return 3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
