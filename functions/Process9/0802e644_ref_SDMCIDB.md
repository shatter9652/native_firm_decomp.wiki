# `ref_SDMCIDB`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802e644` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`0802e644_ref_SDMCIDB.c`](../../../src/Process9/c/0802e644_ref_SDMCIDB.c) |

## Signature

```c
char * ref_SDMCIDB(undefined4 param_1,int param_2,int param_3);
```

## Callers

- `0802c680 FUN_0802c680`
- `0802c6d0 FUN_0802c6d0`

## Callees

_Leaf: no resolved direct calls._

## Referenced strings

```
0802e668 "SDMCIDB"
0802e674 "NANDIDB"
0802e680 "NANDTDB"
0802e68c "TEMPIDB"
0802e698 "TEMPTDB"
```

## Decompiled body

```c
char * ref_SDMCIDB(undefined4 param_1,int param_2,int param_3)

{
  if (param_2 == 0) {
    if (param_3 != 0) {
      return "NANDIDB";
    }
    return "NANDTDB";
  }
  if (param_2 != 2) {
    if (param_3 != 0) {
      return "SDMCIDB";
    }
    return "TEMPTDB";
  }
  return "TEMPIDB";
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
