# `wrap_Break_0804c6b8`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804c6b8` |
| Size | `0x3a` bytes |
| Kind | wrapper (single call) |
| Source | [`0804c6b8_wrap_Break_0804c6b8.c`](../../../src/Process9/c/0804c6b8_wrap_Break_0804c6b8.c) |

## Signature

```c
undefined4 * wrap_Break_0804c6b8(undefined4 *param_1);
```

## Callers

- `0808cc84 wrap_Break_0808cc84`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Referenced data

- `0804c6f4 undefined4`
- `08090294 undefined *`

## Decompiled body

```c
undefined4 * wrap_Break_0804c6b8(undefined4 *param_1)

{
  undefined4 *puVar1;
  undefined4 *puVar2;
  
  *param_1 = DAT_0804c6f4;
  if (param_1[3] != 0) {
    wrap_Break_08061bfc();
  }
  if (param_1[4] != 0) {
    wrap_Break_08061bfc();
  }
  puVar1 = (undefined4 *)param_1[4];
  if (puVar1 != (undefined4 *)0x0) {
    do {
      puVar2 = (undefined4 *)puVar1[1];
      puVar1[1] = 0;
      *puVar1 = 0;
      puVar1 = puVar2;
    } while (puVar2 != (undefined4 *)0x0);
    param_1[4] = 0;
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
