# `ref_Media_status`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080371e4` |
| Size | `0x80` bytes |
| Kind | regular |
| Source | [`080371e4_ref_Media_status.c`](../../../src/Process9/c/080371e4_ref_Media_status.c) |

## Signature

```c
undefined4 ref_Media_status(uint param_1,int param_2);
```

## Callers

- `08035f72 FUN_08035f72`
- `08035fa4 FUN_08035fa4`

## Callees

- `080614dc FUN_080614dc`
- `08057f9c FUN_08057f9c`
- `0803839c FUN_0803839c`
- `080383cc FUN_080383cc`
- `08054226 FUN_08054226`
- `080602ac FUN_080602ac`
- `08060042 FUN_08060042`
- `080577fc FUN_080577fc`

## Referenced strings

```
08037264 "Media status == "
0803727c "Volume == "
08037288 "Volume is dirty"
08037298 "Volume is clean"
```

## Referenced data

- `08037278 undefined4`

## Decompiled body

```c
undefined4 ref_Media_status(uint param_1,int param_2)

{
  bool bVar1;
  int iVar2;
  int iVar3;
  char *pcVar4;
  undefined1 *puVar5;
  undefined8 uVar6;
  undefined1 auStack_28 [24];
  
  iVar2 = FUN_080614dc(param_1);
  iVar3 = FUN_08054226(iVar2);
  if ((iVar3 == 0) && (uVar6 = FUN_0803839c(iVar2), (int)uVar6 == 0)) {
    bVar1 = false;
  }
  else {
    bVar1 = true;
  }
  FUN_080577fc("Media status == ",0);
  FUN_080577fc(*(undefined4 *)(DAT_08037278 + param_2 * 4),1);
  FUN_080383cc("Volume == ",iVar2 + 0x14,1);
  if (bVar1) {
    pcVar4 = "Volume is dirty";
  }
  else {
    pcVar4 = "Volume is clean";
  }
  FUN_080577fc(pcVar4,1);
  FUN_08057f9c(auStack_28,0x41,0);
  puVar5 = (undefined1 *)FUN_080602ac((int)auStack_28,0);
  FUN_08060042(puVar5,0);
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
