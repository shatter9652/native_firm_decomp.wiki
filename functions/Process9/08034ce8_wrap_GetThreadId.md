# `wrap_GetThreadId`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08034ce8` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`08034ce8_wrap_GetThreadId.c`](../../../src/Process9/c/08034ce8_wrap_GetThreadId.c) |

## Signature

```c
undefined4 wrap_GetThreadId(void);
```

## Callers

- `08058250 FUN_08058250`

## Callees

- `08085e18 GetThreadId`

## Referenced data

- `08034cf8 undefined4`
- `0808f79c undefined4`

## Decompiled body

```c
undefined4 wrap_GetThreadId(void)

{
  undefined4 in_r3;
  undefined4 local_8;
  
  local_8 = in_r3;
  nn::svc::GetThreadId(&local_8,*DAT_08034cf8);
  return local_8;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
