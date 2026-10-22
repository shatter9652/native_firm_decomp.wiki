# `wrap_Break_0808cc84`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0808cc84` |
| Size | `0x8c` bytes |
| Kind | wrapper (single call) |
| Source | [`0808cc84_wrap_Break_0808cc84.c`](../../../src/Process9/c/0808cc84_wrap_Break_0808cc84.c) |

## Signature

```c
undefined4 * wrap_Break_0808cc84(undefined4 *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0804c6b8 wrap_Break_0804c6b8`

## Referenced data

- `0808cd10 undefined4`
- `0808cd14 undefined4`

## Decompiled body

```c
undefined4 * wrap_Break_0808cc84(undefined4 *param_1)

{
  undefined4 uVar1;
  undefined4 *puVar2;
  undefined4 *puVar3;
  
  *param_1 = DAT_0808cd10;
  puVar2 = (undefined4 *)param_1[0xf0a];
  if (puVar2 != (undefined4 *)0x0) {
    do {
      puVar3 = (undefined4 *)puVar2[1];
      puVar2[1] = 0;
      *puVar2 = 0;
      puVar2 = puVar3;
    } while (puVar3 != (undefined4 *)0x0);
    param_1[0xf0a] = 0;
  }
  uVar1 = DAT_0808cd14;
  param_1[0xefe] = DAT_0808cd14;
  if (param_1[0xf07] != 0) {
    param_1[0xf07] = 0;
  }
  puVar2 = wrap_Break_0804c6b8(param_1 + 0xefe);
  puVar2[-0x1ec] = uVar1;
  if (puVar2[-0x1e3] != 0) {
    puVar2[-0x1e3] = 0;
  }
  puVar2 = wrap_Break_0804c6b8(puVar2 + -0x1ec);
  puVar2 = wrap_Break_0804c6b8(puVar2 + -0xccc);
  puVar2 = wrap_Break_0804c6b8(puVar2 + -0x45);
  return puVar2 + -1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
