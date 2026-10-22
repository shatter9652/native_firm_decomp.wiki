# `wrap_Break`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000988` |
| Size | `0x28` bytes |
| Kind | wrapper (single call) |
| Source | [`14000988_wrap_Break.c`](../../../src/loader/c/14000988_wrap_Break.c) |

## Signature

```c
undefined4 wrap_Break(void);
```

## Callers

- `140004a4 ref_fs_LDR`

## Callees

- `14001d00 Break`

## Referenced data

- `140009b0 undefined4`
- `14005298 undefined4`
- `140009b4 undefined4`
- `140009b8 undefined4`

## Decompiled body

```c
undefined4 wrap_Break(void)

{
  if (*DAT_140009b0 == 0) {
    nn::svc::Break(DAT_140009b4,0x140009a4);
  }
  return *(undefined4 *)(DAT_140009b8 + 4);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
