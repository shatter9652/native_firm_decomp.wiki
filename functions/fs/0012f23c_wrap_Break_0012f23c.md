# `wrap_Break_0012f23c`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0012f23c` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`0012f23c_wrap_Break_0012f23c.c`](../../../src/fs/c/0012f23c_wrap_Break_0012f23c.c) |

## Signature

```c
void wrap_Break_0012f23c(int *param_1);
```

## Callers

- `0012f288 wrap_Break_0012f23c_0012f288`

## Callees

- `0011d9cc wrap_Break`

## Supervisor calls

- `svc 0x24`

## Decompiled body

```c
void wrap_Break_0012f23c(int *param_1)

{
  if ((char)param_1[1] == '\0') {
    software_interrupt(WaitSynchronization1);
    if (*param_1 < 0) {
      wrap_Break();
    }
    *(undefined1 *)(param_1 + 1) = 1;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
