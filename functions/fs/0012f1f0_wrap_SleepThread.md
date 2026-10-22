# `wrap_SleepThread`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0012f1f0` |
| Size | `0x40` bytes |
| Kind | wrapper (single call) |
| Source | [`0012f1f0_wrap_SleepThread.c`](../../../src/fs/c/0012f1f0_wrap_SleepThread.c) |

## Signature

```c
undefined1 wrap_SleepThread(void);
```

## Callers

- `00129510 FUN_00129510`

## Callees

- `00124368 SleepThread`

## Referenced data

- `0012f230 undefined4`
- `0012f234 undefined4`
- `0012f238 undefined4`

## Decompiled body

```c
undefined1 wrap_SleepThread(void)

{
  byte bVar1;
  int iVar2;
  
  iVar2 = DAT_0012f234;
  bVar1 = *(byte *)(DAT_0012f234 + 0x86);
  while ((bVar1 & 1) == 0) {
    nn::svc::SleepThread(DAT_0012f238,0);
    bVar1 = *(byte *)(iVar2 + 0x86);
  }
  return *(undefined1 *)(iVar2 + 6);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
