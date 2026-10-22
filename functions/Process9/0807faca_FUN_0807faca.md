# `FUN_0807faca`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807faca` |
| Size | `0x9a` bytes |
| Kind | regular |
| Source | [`0807faca_FUN_0807faca.c`](../../../src/Process9/c/0807faca_FUN_0807faca.c) |

## Signature

```c
undefined4 FUN_0807faca(undefined4 param_1,char *param_2,uint param_3,char *param_4,char *param_5);
```

## Callers

- `08080b04 FUN_08080b04`

## Callees

- `0806110e thunk_FUN_0806110e`
- `08034620 FUN_08034620`

## Decompiled body

```c
undefined4 FUN_0807faca(undefined4 param_1,char *param_2,uint param_3,char *param_4,char *param_5)

{
  char *pcVar1;
  char cVar2;
  int iVar3;
  char *pcVar4;
  char local_28 [12];
  char local_1c [4];
  undefined4 local_18;
  
  pcVar1 = local_28;
  local_18 = 1;
  if ((param_3 & 0x1f) >> 3 == 0) {
    local_18 = 0;
  }
  else {
    pcVar4 = param_4;
    if ((int)(param_3 << 0x1c) < 0) {
      thunk_FUN_0806110e(local_28,0,10);
      iVar3 = 0;
      do {
        cVar2 = *param_4;
        pcVar4 = local_28;
        if (cVar2 == 0) break;
        if ((int)cVar2 - 0x41U < 0x1a) {
          cVar2 = cVar2 + ' ';
        }
        *pcVar1 = cVar2;
        pcVar1 = pcVar1 + 1;
        param_4 = param_4 + 1;
        iVar3 = iVar3 + 1;
        pcVar4 = local_28;
      } while (iVar3 < 10);
    }
    param_4 = pcVar4;
    if ((int)(param_3 << 0x1b) < 0) {
      local_1c[0] = '\0';
      local_1c[1] = '\0';
      local_1c[2] = '\0';
      local_1c[3] = '\0';
      iVar3 = 0;
      pcVar1 = local_1c;
      do {
        cVar2 = *param_5;
        if (cVar2 == 0) break;
        if ((int)cVar2 - 0x41U < 0x1a) {
          cVar2 = cVar2 + ' ';
        }
        *pcVar1 = cVar2;
        pcVar1 = pcVar1 + 1;
        param_5 = param_5 + 1;
        iVar3 = iVar3 + 1;
      } while (iVar3 < 4);
      param_5 = local_1c;
    }
  }
  if (param_2 != (char *)0x0) {
    param_2[1] = '\0';
    *param_2 = '\0';
    FUN_08034620(param_2,param_4,param_5,1);
  }
  return local_18;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
