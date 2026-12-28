# ScratchOS documentation

ScratchOS is an experimental x86 operating system. These guides describe the code and tools in this repository. Start with the build guide if you want to run it, or the architecture guide if you want to read the kernel.

| Guide | What it covers |
| --- | --- |
| [Build and run](building.md) | Dependencies, disk images, QEMU, ISO boot, and common setup problems |
| [Kernel architecture](architecture.md) | Boot sequence, memory, tasks, storage, drivers, and source entry points |
| [User programs and syscalls](userland.md) | ELF programs, build flags, installation, and the syscall interface |
| [Development workflow](development.md) | Rebuilding, guest checks, debugging, and reporting problems |

The [roadmap](../todo.txt) tracks future work. The [hardening notes](../hardening_audit.md) contain review items that still need to be checked against the code.

The documentation is in English. Some guest messages, source comments, and build script output are still in Turkish.

[Back to the project](../README.md)
