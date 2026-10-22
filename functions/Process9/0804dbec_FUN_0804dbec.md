# `FUN_0804dbec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804dbec` |
| Size | `0x16` bytes |
| Kind | regular |
| Source | [`0804dbec_FUN_0804dbec.c`](../../../src/Process9/c/0804dbec_FUN_0804dbec.c) |

## Signature

```c
void FUN_0804dbec(void);
```

## Callers

- `08065868 FUN_08065868`
- `0804ff5c FUN_0804ff5c`
- `08057d58 FUN_08057d58`

## Callees

- `0805bd24 FlushProcessDataCache`
- `08061bfc wrap_Break_08061bfc`

## Referenced data

- `0804dc04 undefined4`
- `0808f5b0 undefined4`

## Decompiled body

```c
void FUN_0804dbec(void)

{
  int iVar1;
  
  iVar1 = nn::svc::FlushProcessDataCache();
  if (iVar1 < 0) {
    wrap_Break_08061bfc();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
