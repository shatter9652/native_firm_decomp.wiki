# Naming and symbols

The image is stripped: no function, data or file symbol survived the original
build. Every name in this wiki is either an address (`FUN_<addr>`,
`DAT_<addr>`) or a name derived from evidence inside the module. The prefix tells
you which.

| Prefix | Evidence | Example |
|---|---|---|
| `ctr_entry` | entry point of the module | `ctr_entry` at `08028000` |
| `svc_<Name>` | body is exactly `svc #n` + return | `svc_SendSyncRequest` |
| `wrap_<Name>` | the body's only call goes to `<Name>` | `wrap_CloseHandle` |
| `thunk_<Name>` | body is a single branch to `<Name>` | `thunk_DeleteThread` |
| `ref_<text>` | references one distinctive string | `ref_PxiFS0` |
| `port_<name>` | references a service/port name | — |
| `FUN_<addr>` | no evidence — address is the identity | `FUN_08061dbc` |
| `DAT_<addr>` | data object, exported as an absolute-address macro | `DAT_08094c8c` |

## Rules

- **Deterministic**: the labeller walks address order and resolves collisions
  with an `_<addr>` suffix, so two runs give the same names.
- **Idempotent**: it only renames `FUN_*`, and it collapses stacked prefixes and
  repeated address suffixes, so re-running never produces `wrap_wrap_Break`.
- **C-safe**: raw Ghidra spellings (with `:`, `/`, `@`) are mapped through
  `symbols/<Module>.namefix.csv`; the raw spelling stays in the CSV.
- **Stable**: the address is always in the file name, so a rename never breaks a
  link — search the address.

## Why so many `FUN_`

Most routines in a stripped firmware genuinely leave no local evidence: they
have no strings, wrap no syscall, and are not a unique callee. Guessing a name
from the shape of one call site would put wrong information in the wiki, which
is worse than an honest `FUN_<addr>`. If you identify one, name it — see
`docs/06-symbols.md` for how to make the change permanent.

## Symbol files

| File | Contents |
|---|---|
| `symbols/<Module>.csv` | `Location,Name,Namespace,Mode,Size,Segment` |
| `symbols/<Module>.sym` | `address name`, for emulators and debuggers |
| `symbols/all.csv`, `all.sym` | every module in one table |
| `symbols/<Module>.namefix.csv` | raw → C identifier map |

Load the `.sym` file into Ghidra/IDA/Citra to get these names directly.
