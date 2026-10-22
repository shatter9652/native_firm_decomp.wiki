# native.firm decompilation wiki

Reference for the 3DS `native.firm` modules recovered by the export
pipeline in this tree. Every number here is measured from the
Ghidra program or from `firms/native.firm` itself.

## Processes

- **[loader](processes/loader.md)** — ARM11 loader: brings up the first user processes and hands control to pm. (105 functions)
- **[pm](processes/pm.md)** — ARM11 process manager: creates, starts and terminates processes, owns their handles. (144 functions)
- **[pxi](processes/pxi.md)** — ARM11 PXI service: the inter-process SPI/GPIO bridge to the ARM9 side. (109 functions)
- **[sm](processes/sm.md)** — ARM11 service manager: SRV: registration and lookup of named services. (102 functions)
- **[fs](processes/fs.md)** — ARM11 file system service: mounts SD/NAND, exposes FS: and AM: style sessions. (1550 functions)
- **[Process9](processes/Process9.md)** — ARM9 privileged process: NAND/NOR access, title installation, ARM9 services. (3903 functions)

## Reference

- [Memory map](reference/memory-map.md)
- [Supervisor calls](reference/svc.md)
- [Naming and symbols](reference/naming.md)
- [Function index](functions/Process9/index.md)

## Source and build

The matching source tree is `src/<module>/c/*.c` with headers in
`include/`. See `docs/` for the pipeline, the compiler, and how to
patch a module.

> Decompiler output is a reconstruction. Names, types and statement
> shapes are inferred; addresses are exact.
