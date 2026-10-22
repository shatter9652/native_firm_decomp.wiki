# `wrap_switch8_r3_0807a25c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807a25c` |
| Size | `0x28` bytes |
| Kind | wrapper (single call) |
| Source | [`0807a25c_wrap_switch8_r3_0807a25c.c`](../../../src/Process9/c/0807a25c_wrap_switch8_r3_0807a25c.c) |

## Signature

```c
undefined4 wrap_switch8_r3_0807a25c(uint param_1);
```

## Callers

- `0808771c FUN_0808771c`

## Callees

- `0805f9d8 switch8_r3`

## Referenced data

- `0807a298 undefined4`
- `0807a266 undefined1`
- `0807a26d undefined1`
- `08094eb4 undefined1`

## Decompiled body

```c
/* WARNING: Function: switch8_r3 replaced with injection: switch8_r3 */
/* WARNING (jumptable): Removing unreachable block (ram,0x0807a262) */
/* WARNING: Removing unreachable block (ram,0x0807a262) */

undefined4 wrap_switch8_r3_0807a25c(uint param_1)

{
  uint uVar1;
  undefined4 uVar2;
  
                    /* WARNING: Could not recover jumptable at 0x0807a262. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  uVar1 = param_1;
  if (switchdataD_0807a267 <= param_1) {
    uVar1 = (uint)switchdataD_0807a267;
  }
  uVar2 = (*(code *)(&BYTE_0807a267 + (uint)(&BYTE_0807a267)[uVar1] * 2))(param_1,DAT_0807a298);
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
