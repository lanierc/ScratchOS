# Kernel architecture

[Documentation index](README.md)

ScratchOS uses a monolithic 32-bit x86 kernel. Drivers, filesystems, networking, and the desktop run in kernel space. Separately linked ELF programs run through the user-mode task and syscall machinery.

## Boot sequence

The Multiboot entry point is in [boot/boot.s](../boot/boot.s). It saves the boot information, builds initial page mappings, sets up a stack, and transfers control to C. The kernel is linked into the higher-half address range at `0xC0000000`; see [linker.ld](../linker.ld).

[kernel_main](../kernel/core/kernel.c) initializes the system in roughly this order:

1. Serial logging, GDT, IDT, and PIC remapping.
2. Multiboot validation, physical memory allocation, paging, and the heap.
3. LAFS, TCP state, and the 100 Hz timer.
4. The VFS root and an attempted Ext2 mount at `/mnt`.
5. PCI discovery and a UDP test listener.
6. Multitasking, the TSS, initial kernel tasks, and keyboard input.
7. Syscalls and the lash shell.

Graphics startup is exposed separately through the shell. Read the entry function when changing initialization order: later components depend on memory allocation, interrupts, and device discovery being available.

## Memory and execution

| Component | Source | Role |
| --- | --- | --- |
| Physical allocator | [pmm.c](../kernel/mm/pmm.c) | Tracks physical frames with a bitmap |
| Paging | [paging.c](../kernel/mm/paging.c) | Manages page mappings |
| Heap | [kheap.c](../kernel/mm/kheap.c) | Provides kernel dynamic allocation |
| Tasks | [task.c](../kernel/proc/task.c) | Task state and scheduling |
| TSS | [tss.c](../kernel/proc/tss.c) | Privilege-transition stack setup |
| ELF loader | [elf.c](../kernel/proc/elf.c) | Loads user executables |
| Syscalls | [syscall.c](../kernel/proc/syscall.c) | Handles user requests through `int 0x80` |

Ring 3 support is not a statement that all isolation and input validation have been audited. The hardening checklist is separate from the implementation overview.

## Storage

The [VFS](../kernel/fs/vfs.c) provides a common interface for filesystem nodes and mount points. [LAFS](../kernel/fs/lafs.c) supplies the root filesystem. [Ext2](../kernel/fs/ext2.c) supplies read support for the second disk. The [ATA driver](../kernel/drivers/ata.c) handles disk I/O.

Host-side disk tools live in `scripts/`. Their format assumptions must stay compatible with the kernel. In particular, the LAFS import tool currently limits a file to 14 blocks of 512 bytes, or 7,168 bytes. A 10 MiB image does not remove that per-file import limit.

## Networking and devices

[net.c](../kernel/net/net.c), [tcp.c](../kernel/net/tcp.c), and [socket.c](../kernel/net/socket.c) contain the network stack and socket operations. NIC drivers are in `kernel/drivers/`. The default QEMU launch selects RTL8139; E1000 code is also present.

The socket API resembles BSD sockets, but its wrappers and error behavior are project-specific. Do not assume host networking programs can be compiled unchanged.

## Shell and desktop

[shell.c](../kernel/ui/shell.c) implements lash and its built-in commands. [gui.c](../kernel/ui/gui.c) implements the desktop, window handling, and built-in applications. [vbe.c](../kernel/drivers/vbe.c) handles framebuffer drawing, while [font.c](../kernel/drivers/font.c) handles bitmap text.

The desktop's built-in applications are kernel UI code. They are distinct from the ELF programs in `userland/`.
