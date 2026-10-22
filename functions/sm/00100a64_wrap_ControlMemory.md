# `wrap_ControlMemory`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00100a64` |
| Size | `0x90` bytes |
| Kind | wrapper (single call) |
| Source | [`00100a64_wrap_ControlMemory.c`](../../../src/sm/c/00100a64_wrap_ControlMemory.c) |

## Signature

```c
int wrap_ControlMemory(uint param_1);
```

## Callers

- `00100d84 FUN_00100d84`

## Callees

- `0010222c ControlMemory`

## Referenced data

- `00100af4 undefined4`
- `00100af8 undefined4`
- `00106024 undefined4`

## Decompiled body

```c
int wrap_ControlMemory(uint param_1)

{
  int iVar1;
  uint uVar2;
  int iVar3;
  undefined1 auStack_10 [4];
  
  iVar1 = DAT_00100af8;
  iVar3 = DAT_00100af4;
  if ((param_1 & 0xfff) == 0) {
    uVar2 = *(uint *)(DAT_00100af8 + 8);
    if (uVar2 < param_1) {
      iVar3 = nn::svc::ControlMemory(auStack_10,uVar2 + 0x8000000,0,param_1 - uVar2,3,3);
      if (iVar3 < 0) {
        return iVar3;
      }
    }
    else {
      iVar3 = nn::svc::ControlMemory(auStack_10,param_1 + 0x8000000,0,uVar2 - param_1,1,0);
      if (iVar3 < 0) {
        return iVar3;
      }
    }
    *(uint *)(iVar1 + 8) = param_1;
  }
  return iVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
