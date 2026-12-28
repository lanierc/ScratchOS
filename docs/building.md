# Build and run

[Documentation index](README.md)

## Host tools

Use a Linux host with Make, GCC capable of producing 32-bit objects, GNU binutils, NASM, Python 3, and QEMU. The GRUB ISO path also requires `grub-mkrescue` and xorriso. On Debian or Ubuntu:

```sh
sudo apt install build-essential gcc-multilib nasm python3 qemu-system-x86 \
    e2fsprogs grub-common grub-pc-bin xorriso
```

From an existing checkout, enter the repository root. Quote paths containing spaces:

```sh
cd '/path/to/scratch os'
make all
```

The [Makefile](../Makefile) is the reference build entry point. It compiles the kernel, creates `output/disk.img` if needed, and runs the userland build script.

## Build outputs and data lifetime

| Output | Purpose |
| --- | --- |
| `output/scratchos.bin` | Multiboot kernel binary |
| `output/disk.img` | 10 MiB LAFS guest disk |
| `userland/bin/*.elf` | Compiled user programs |
| `output/ext2.img` | Separate Ext2 disk, created manually |
| `output/scratchos.iso` | GRUB ISO produced by `make iso` |

**The userland build reformats the LAFS disk before installing programs.** This happens through `make all`, `make run`, and `make iso`. Copy `output/disk.img` somewhere safe before rebuilding if it contains files you want to keep. Stop QEMU before modifying its disk images.

`make clean` removes kernel build outputs and the LAFS disk. It does not remove the Ext2 image.

## Prepare the second disk

The QEMU command in `make run` requires `output/ext2.img`, but the build does not create it. Create an empty filesystem once:

```sh
mkdir -p output
if [ ! -e output/ext2.img ]; then
    truncate -s 32M output/ext2.img
    mkfs.ext2 -F output/ext2.img
fi
make run
```

The kernel attempts to mount the second ATA disk at `/mnt` when the mount directory exists and the Ext2 driver recognizes the filesystem. Ext2 support is for reading.

## Boot without rebuilding

Use this command after a successful build to preserve the current LAFS disk:

```sh
qemu-system-i386 -m 256 \
    -drive format=raw,file=output/disk.img \
    -drive format=raw,file=output/ext2.img \
    -kernel output/scratchos.bin -vga std \
    -net nic,model=rtl8139 -net user
```

This matches the main Makefile's virtual hardware: 256 MiB RAM, standard VGA, an RTL8139 NIC, user-mode networking, and two disks.

## Boot with GRUB

```sh
make iso
qemu-system-i386 -m 256 -boot d -cdrom output/scratchos.iso \
    -drive format=raw,file=output/disk.img \
    -drive format=raw,file=output/ext2.img \
    -vga std -net nic,model=rtl8139 -net user
```

The [ISO script](../scripts/make_iso.sh) requests an 800 x 600, 32-bit framebuffer through GRUB. The ISO contains the kernel, not the writable disk images. Direct kernel boot and GRUB boot can supply different video information; use the GRUB path when investigating framebuffer setup.

## First commands

At the lash prompt, try `help`, `mem`, `ls`, and `exec hello`. Run `vinit` to request the desktop. The supplied keyboard driver includes a Turkish Q layout, so key mappings may differ from the host layout.

## Setup problems

| Symptom | Check |
| --- | --- |
| Compiler cannot produce 32-bit objects | Install the host's GCC multilib support |
| QEMU cannot open `output/ext2.img` | Create the second image using the steps above |
| `grub-mkrescue` is missing | Install GRUB tools and xorriso |
| Guest files disappear after a build | The userland installer reformats the LAFS image |
| A program cannot be found | Run `ls`; installed program names omit `.elf`, for example `exec hello` |
| Desktop fails to initialize | Try GRUB boot and capture serial output as described in the development guide |

[Development and debugging](development.md)
