# `wrap_ArbitrateAddress_0011e2e0_0011be7c`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011be7c` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`0011be7c_wrap_ArbitrateAddress_0011e2e0_0011be7c.c`](../../../src/fs/c/0011be7c_wrap_ArbitrateAddress_0011e2e0_0011be7c.c) |

## Signature

```c
undefined4 * wrap_ArbitrateAddress_0011e2e0_0011be7c(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0010d534 FUN_0010d534`
- `00116170 FUN_00116170`
- `0010b830 FUN_0010b830`
- `0010bd78 FUN_0010bd78`
- `0011bff0 FUN_0011bff0`
- `00117534 FUN_00117534`
- `00119440 FUN_00119440`
- `0010ba24 FUN_0010ba24`
- `00120564 FUN_00120564`
- `00120bec FUN_00120bec`
- `00114cc4 FUN_00114cc4`
- `0011be8c FUN_0011be8c`
- `0010ba88 FUN_0010ba88`
- `0010bb80 FUN_0010bb80`
- `0010d448 FUN_0010d448`
- `0011c2e0 FUN_0011c2e0`
- `0010cb20 FUN_0010cb20`
- `0010cc40 FUN_0010cc40`
- `0010d168 FUN_0010d168`
- `001196cc FUN_001196cc`
- `00121074 FUN_00121074`
- `00120304 FUN_00120304`
- `00121698 FUN_00121698`
- `00119690 FUN_00119690`
- `0010b938 FUN_0010b938`
- `0010d560 FUN_0010d560`
- `00104006 FUN_00104006`
- `0010cbf4 FUN_0010cbf4`
- `0010d418 FUN_0010d418`
- `0010caa6 FUN_0010caa6`
- `0010b870 FUN_0010b870`
- `001065d4 FUN_001065d4`
- `00104128 FUN_00104128`
- `001033cc FUN_001033cc`
- `0011949c FUN_0011949c`
- `0010bc88 FUN_0010bc88`
- `00110f42 FUN_00110f42`
- `0010cb88 FUN_0010cb88`
- `001193f8 FUN_001193f8`
- `00115004 FUN_00115004`
- `00115454 FUN_00115454`
- `0011c128 FUN_0011c128`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Decompiled body

```c
undefined4 * wrap_ArbitrateAddress_0011e2e0_0011be7c(undefined4 *param_1,undefined4 param_2)

{
  *param_1 = param_2;
  wrap_ArbitrateAddress_0011e2e0(param_2);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
