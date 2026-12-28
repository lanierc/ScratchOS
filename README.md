<p align="center">
  <img src="assets/logo.png" alt="ScratchOS logo" width="220" />
</p>

# ScratchOS

ScratchOS is a small 32-bit x86 operating system written in C and assembly. It has a monolithic kernel, a command-line shell called lash, and a framebuffer desktop. The project explores booting, memory management, drivers, filesystems, networking, and running programs in user mode.

![ScratchOS desktop](assets/desktop.png)

This is a work in progress. QEMU is the development target; support for physical hardware depends on the drivers available in the tree.

## Documentation

Read the [documentation](docs/README.md) for build instructions, kernel architecture, user program development, and debugging.

## Build and run

You need GCC with 32-bit support, GNU binutils, NASM, Make, Python 3, and QEMU. ISO builds also need GRUB and xorriso. On Debian or Ubuntu, the relevant packages are:

```sh
sudo apt install build-essential gcc-multilib nasm python3 qemu-system-x86 \
    e2fsprogs grub-common grub-pc-bin xorriso
```

Run commands from the project directory. Quote the directory name when changing into it:

```sh
cd '/path/to/scratch os'
make all
```

This builds `output/scratchos.bin`, creates a 10 MiB LAFS disk, and compiles and installs the user programs.

**Back up guest files before rebuilding.** The userland build script reformats `output/disk.img` when it installs programs. `make all`, `make run`, and `make iso` invoke that script. `make clean` also deletes the LAFS disk.

`make run` expects a second disk at `output/ext2.img`. If it does not exist, create it once:

```sh
mkdir -p output
if [ ! -e output/ext2.img ]; then
    truncate -s 32M output/ext2.img
    mkfs.ext2 -F output/ext2.img
fi
make run
```

The QEMU configuration uses 256 MiB of RAM, standard VGA, an RTL8139 network card with user-mode networking, and the two disk images. The kernel provides Ext2 read support through the VFS at `/mnt`.

To boot existing build outputs without reinstalling the user programs:

```sh
qemu-system-i386 -m 256 \
    -drive format=raw,file=output/disk.img \
    -drive format=raw,file=output/ext2.img \
    -kernel output/scratchos.bin -vga std \
    -net nic,model=rtl8139 -net user
```

### GRUB ISO

```sh
make iso
```

The result is `output/scratchos.iso`. The ISO contains GRUB and the kernel; the disk images are separate. To boot it with the same guest disks:

```sh
qemu-system-i386 -m 256 -boot d -cdrom output/scratchos.iso \
    -drive format=raw,file=output/disk.img \
    -drive format=raw,file=output/ext2.img \
    -vga std -net nic,model=rtl8139 -net user
```

## Using the system

Run `help` in lash to see the available commands. A few starting points:

| Command | Purpose |
| --- | --- |
| `ls`, `cd`, `cat` | Browse directories and read files |
| `mkdir`, `touch`, `rm`, `rmdir` | Manage files and directories |
| `mem`, `uptime`, `pci` | Inspect memory, uptime, and PCI devices |
| `exec hello` | Run the sample user-mode program |
| `exec guess` | Run the number-guessing game |
| `exec vi` | Open the small text editor |
| `vinit` | Start the graphical interface |
| `reboot`, `shutdown` | Restart or shut down the guest |

The desktop includes a terminal, file browser, text editor, calculator, network status window, and system information window. Networking examples live in `userland/`; inspect their destination addresses before running them.

## Kernel overview

- Multiboot boot path, protected mode, GDT, IDT, interrupts, and serial logging.
- Higher-half kernel at `0xC0000000`, bitmap physical memory allocation, paging, and a kernel heap.
- Task scheduling, Ring 3 execution, an ELF32 loader, and system calls through `int 0x80`.
- VFS, writable LAFS storage, and Ext2 reading.
- ATA/IDE, PCI, PS/2 keyboard and mouse, PIT, VBE graphics, and AC97 audio drivers.
- RTL8139 and E1000 drivers, Ethernet, ARP, IPv4, ICMP, UDP, TCP, and a socket interface.

These are project implementations, not claims of full POSIX compatibility or complete protocol coverage. The user programs use the syscall wrappers in `userland/syscalls.c` rather than a general-purpose C library.

## Source layout

| Path | Contents |
| --- | --- |
| `boot/` | Assembly entry point and early setup |
| `include/` | Kernel headers |
| `kernel/core/` | Initialization, interrupts, panic handling, serial output |
| `kernel/mm/` | Physical memory, paging, heap |
| `kernel/proc/` | Tasks, TSS, syscalls, ELF loading |
| `kernel/fs/` | VFS, LAFS, Ext2 |
| `kernel/drivers/` | Device drivers |
| `kernel/net/` | Network protocols and sockets |
| `kernel/ui/` | Shell and desktop |
| `userland/` | Sample programs, syscall wrappers, linker script |
| `scripts/` | Build, disk image, and ISO tools |

See [the roadmap](todo.txt) for planned work and [the hardening notes](hardening_audit.md) for areas that need review.

## Contributing

For bug reports, include the command you ran, your compiler and QEMU versions, and the output or screenshot showing the problem. For kernel changes, describe how you exercised the affected code in the guest.

## License

[MIT](LICENSE). Written by Muhammed Yasir PEKER.
