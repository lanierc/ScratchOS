# Development workflow

[Documentation index](README.md)

## Before changing code

Read the relevant subsystem and its header together. Check the [architecture guide](architecture.md) for entry points. Keep generated disk images and build artifacts out of source changes.

Stop the guest before rebuilding or importing files. Preserve a copy of any disk containing useful guest data: the regular userland build reformats the root disk.

## Rebuild the kernel

To rebuild only the kernel without invoking the userland installer:

```sh
mkdir -p output
make output/scratchos.bin
```

The Makefile does not generate C header dependencies. After changing a header or compiler flags, force the kernel target to rebuild:

```sh
make -B output/scratchos.bin
```

Then boot the existing disk images using the command in the [build guide](building.md). Use `make all` when you also want to rebuild and reinstall the sample programs.

## Capture boot output

Add `-serial stdio` to the QEMU command to send serial output to the host terminal. To save it to a file instead, use:

```sh
-serial file:output/serial.log
```

These are QEMU options to append to a complete launch command. Serial logging starts early in `kernel_main`, which makes it useful when the graphical display stops updating.

For instruction-level debugging, QEMU's `-S -s` options pause the CPU at startup and expose a GDB server on port 1234. The normal build uses optimization and does not request debug information. Add `-g` to your local compiler flags and rebuild if you need source-level debugging; an optimized build can still make stepping difficult.

## Manual guest checks

Choose checks that exercise the code you changed. A basic smoke test is:

1. Boot and confirm the shell accepts input.
2. Run `help`, `mem`, and `uptime`.
3. Run `ls` and `exec hello` to exercise the filesystem and ELF path.
4. If you changed graphics, run `vinit` and check mouse movement, opening a window, and moving it.
5. If you changed storage, create and read a disposable file, then reboot without rebuilding to check persistence.
6. If you changed networking, inspect the test program's destination address and test against a reachable endpoint.

Record what you actually tested. A successful build alone does not verify task switching, device I/O, or a working desktop. These steps are a suggested procedure, not a claim that every current subsystem passes them.

## Reports and patches

Include the commit, host platform, compiler and QEMU versions, exact launch command, and steps to reproduce a problem. Attach serial output where available. Mention whether you used direct kernel boot or GRUB and whether the disk images were newly created.

For a patch, explain the observed problem, the behavior after the change, and the checks performed. Update these guides when changing build targets, disk formats, or syscall behavior.
