# `Break`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011e1a8` |
| Size | `0x58` bytes |
| Kind | leaf |
| Source | [`0011e1a8_Break.c`](../../../src/fs/c/0011e1a8_Break.c) |

## Signature

```c
undefined8 nn::svc::Break(undefined4 param_1,undefined4 param_2);
```

## Callers

- `001222a4 FUN_001222a4`
- `00105918 FUN_00105918`
- `0011e520 FUN_0011e520`
- `00113bfc FUN_00113bfc`
- `0010ba88 FUN_0010ba88`
- `00122ad0 ref_fs_USER`
- `00113728 FUN_00113728`
- `001263f0 StopDma`
- `001238b0 FUN_001238b0`
- `00105c54 FUN_00105c54`
- `00110fc0 FUN_00110fc0`
- `001144f8 FUN_001144f8`
- `001262fc wrap_Break_001262fc`
- `0012642c FUN_0012642c`
- `00113d0c FUN_00113d0c`
- `00126364 FUN_00126364`
- `00132c90 FUN_00132c90`
- `00114210 FUN_00114210`
- `001323f0 FUN_001323f0`
- `0011de44 FUN_0011de44`
- `00124224 FUN_00124224`
- `00133c38 FUN_00133c38`
- `001147c8 FUN_001147c8`
- `00110350 FUN_00110350`
- `0011d9cc wrap_Break`
- `00105df4 FUN_00105df4`
- `0011dae6 FUN_0011dae6`
- `00133398 FUN_00133398`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x3c`

## Referenced data

- `0011e1f8 undefined4`
- `00136028 undefined4`

## Decompiled body

```c
undefined8 nn::svc::Break(undefined4 param_1,undefined4 param_2)

{
  code *pcVar1;
  
  pcVar1 = (code *)*DAT_0011e1f8;
  if (pcVar1 != (code *)0x0) {
    *DAT_0011e1f8 = 0;
    (*pcVar1)(0,0,0,0,0,param_2);
  }
  software_interrupt(Break);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
