# User programs and syscalls

[Documentation index](README.md)

Programs in `userland/` are freestanding 32-bit ELF executables. They use local syscall wrappers rather than a complete C library. Start with [hello.c](../userland/hello.c) for file and console calls, or [udp_test.c](../userland/udp_test.c) for sockets.

## Entry point and linking

[user.ld](../userland/user.ld) places the program at `0x08048000` and selects `_start`. The `_start` function in [syscalls.c](../userland/syscalls.c) calls `main` and then `_exit`.

The existing [build script](../userland/compile_user.sh) compiles each application with 32-bit freestanding flags, links it with `syscalls.o`, strips the ELF output, reformats the LAFS disk, and installs the programs without their `.elf` suffix.

## Build a small program

Create `userland/demo.c`:

```c
int _write(int file, char *buffer, int length);

void main(void) {
    char message[] = "Hello from user mode!\n";
    _write(1, message, sizeof(message) - 1);
}
```

From the repository root, compile and link it:

```sh
cd userland
mkdir -p bin
gcc -m32 -ffreestanding -fno-stack-protector -fno-pie -fno-pic \
    -mno-sse -mno-sse2 -mno-mmx -Os -c syscalls.c -o syscalls.o
gcc -m32 -ffreestanding -fno-stack-protector -fno-pie -fno-pic \
    -mno-sse -mno-sse2 -mno-mmx -Os -c demo.c -o demo.o
ld -m elf_i386 -T user.ld syscalls.o demo.o -o bin/demo.elf
strip bin/demo.elf
cd ..
```

With QEMU stopped and an existing formatted LAFS image backed up, install it under a fresh name:

```sh
python3 scripts/lafs_tool.py output/disk.img userland/bin/demo.elf demo
```

The importer accepts files up to 7,168 bytes. Check its output for errors. Boot using the direct QEMU command in the [build guide](building.md), then run `exec demo`. Do not use `make run` for this step: its userland rebuild reformats the disk and removes the manually installed program.

To include a program in regular builds, add its compile, link, install, and object cleanup steps to `compile_user.sh`.

## Syscall convention

The call number goes in `EAX`. Arguments use `EBX`, `ECX`, `EDX`, `ESI`, and `EDI` in that order. The caller executes `int 0x80`; return values use `EAX`.

The definitions are in [include/syscall.h](../include/syscall.h), with handlers in [kernel/proc/syscall.c](../kernel/proc/syscall.c).

| Number | Name | Purpose |
| --- | --- | --- |
| 0 | `SYS_UPTIME` | Read timer ticks |
| 1 | `SYS_WRITE` | Legacy string output |
| 2 | `SYS_EXIT` | Exit the current task |
| 3 | `SYS_GETCHAR` | Read keyboard input |
| 4 | `SYS_OPEN` | Open a file |
| 5 | `SYS_READ` | Read from a descriptor |
| 6 | `SYS_WRITE_FD` | Write through a descriptor |
| 7 | `SYS_CLOSE` | Close a descriptor |
| 8 | `SYS_SBRK` | Adjust the user heap break |
| 9 | `SYS_CLEAR` | Clear the console |
| 10–16 | Socket calls | Socket, bind, sendto, recvfrom, connect, listen, accept |

## Compatibility limits

The current `_open` wrapper forwards only the filename; its `flags` and `mode` parameters are not passed through. `_exit` does not forward its status argument. The socket send and receive wrappers do not forward their `flags` arguments.

`_fstat`, `_isatty`, `_lseek`, `_kill`, and `_getpid` include placeholder behavior. Their existence does not mean a libc port is complete. Check wrappers and handlers before depending on POSIX semantics.
