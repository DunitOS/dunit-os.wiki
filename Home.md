# Dunit OS Green Tea

**Dunit OS Green Tea** is an experimental x86_64 operating system built as a practical playground for low-level OS development. The project combines a Rust `no_std` kernel, a C/NASM hardware layer, Limine boot flow, a growing userspace runtime, and a custom graphical shell.

The goal of Dunit is not just to show a boot screen. The system is being developed as a real foundation for a small desktop OS: memory management, VFS, userspace ELF execution, process records, syscalls, terminal mode, GUI mode, and honest runtime semantics.

---

## Project Identity

The current system identity is **Green Tea**.

Green Tea is the visual and technical direction of Dunit OS: dark surfaces, calm green accents, clean UI, and a lightweight desktop environment. The interface is designed to feel like Dunit's own shell rather than a clone of another OS.

The Green Tea direction focuses on:

- fast boot and simple debugging;
- readable terminal-first workflows;
- a modern GUI foundation;
- honest subsystem state instead of fake success;
- a process model that can grow into real cooperative multitasking.

---

## Current Architecture

Dunit is organized into clear layers:

```text
Userspace Rust ELF apps
        |
        v
libdunit syscall wrappers
        |
        v
Rust kernel: process table, VFS, ELF, memory, terminal, GUI loop
        |
        v
C/NASM HAL: boot handoff, GDT, IDT, interrupts, syscall entry
        |
        v
Limine bootloader
```

### Bootloader

Dunit uses **Limine**. Limine provides boot protocol services, framebuffer information, memory map data, and hands control to the kernel.

### HAL

The hardware abstraction layer lives in `hal/` and is written in C and NASM. It is responsible for early low-level CPU setup and hardware entry points:

- GDT setup;
- IDT setup;
- interrupt handling;
- exception path;
- syscall entry;
- context-switching stubs for future scheduler work.

### Kernel

The kernel lives in `kernel/src/` and is written in Rust without the standard library. It contains:

- physical memory management;
- virtual memory management;
- heap allocation;
- VFS and MemFS;
- initrd extraction;
- process table;
- scheduler foundation;
- ELF loading;
- terminal mode;
- built-in GUI shell.

### Userspace

Userspace apps live in `userspace/system_apps/`. They are built as standalone Rust ELF binaries and use `libdunit` for syscall wrappers and basic runtime utilities.

Current examples include filesystem tests, argument ABI tests, scheduler tests, image/BMP utilities, and demo ELF applications.

---

## What Works Now

| Subsystem | Status |
| --- | --- |
| Boot | Limine boot works with terminal and GUI entries. |
| Framebuffer | Kernel receives framebuffer data and renders directly. |
| Memory | PMM, VMM, heap, and AddressSpace foundation exist. |
| VFS | VFS and MemFS work as the current root filesystem foundation. |
| Initrd | Built apps and assets are extracted into the in-memory filesystem. |
| Userspace ELF | Runtime ELF execution works with argv/env ABI. |
| Stdout/stderr | Userspace output is wired into kernel-side terminal/log handling. |
| Fault recovery | Recoverable user faults are handled without killing the whole OS. |
| Processes | Process table, parent/child foundation, spawn/wait foundation, and states exist. |
| Scheduler | Cooperative scheduler foundation exists; real context switching is still future work. |
| GUI | Green Tea GUI shell renders wallpaper, windows, dock, widgets, cursor, and back buffer. |

---

## Process Model Direction

Dunit is moving away from a single active exec model toward a real process table. The intended model is:

- each PID refers to a real process record;
- process records own their address space and execution state;
- parent/child relationships are explicit;
- `spawn` creates a real process record;
- `wait` returns honest status only for real child records;
- not-started or prepared processes do not fake `Exited(0)`.

The project intentionally avoids fake success. If a subsystem is not implemented yet, it should report a truthful state such as `Prepared`, `NotStarted`, `EAGAIN`, `ENOSYS`, or `EOPNOTSUPP`.

---

## Syscall ABI

Dunit uses the x86_64 `syscall` instruction.

Register convention:

| Purpose | Register |
| --- | --- |
| Syscall number | `RAX` |
| Argument 1 | `RDI` |
| Argument 2 | `RSI` |
| Argument 3 | `RDX` |
| Argument 4 | `R10` |
| Argument 5 | `R8` |
| Argument 6 | `R9` |
| Return value | `RAX` |

Negative return values represent errors.

Implemented or foundation-level syscall areas include:

- process exit;
- file read/write/open/close;
- framebuffer access;
- keyboard and mouse input;
- process spawn/wait/getpid/kill;
- sleep;
- getcwd/chdir;
- cooperative yield.

---

## GUI Mode

The current GUI is still kernel-side, but it is no longer just a static mockup. It includes:

- Green Tea wallpaper;
- dark theme;
- rounded windows;
- top panel;
- centered dock;
- three real dock icons;
- black icon backing;
- clickable widgets;
- brightness control foundation;
- mouse cursor drawing;
- back buffer;
- dirty cursor redraw.

The long-term direction is to move GUI services toward userspace processes and keep the kernel responsible for primitives, isolation, and scheduling.

---

## Building and Running

Required tools:

- `gcc`
- `nasm`
- `make`
- `xorriso`
- `ld.lld`
- Rust nightly with `rust-src`
- `qemu-system-x86_64`

Build the normal ISO:

```bash
git clone https://github.com/susopki/dunit-os.git
cd dunit-os
make iso
```

Run with QEMU and boot selection:

```bash
qemu-system-x86_64 -boot d,menu=on -cdrom build/microkernel.iso -m 512M \
  -serial stdio -display sdl,grab-mod=lctrl-lalt,show-cursor=off
```

Automated testing is done through `build_and_run_multipass.py`, which builds the image, starts QEMU, captures serial logs, stops the VM automatically, and reports the result.

---

## Useful Terminal Commands

Inside Dunit terminal mode:

```text
help
ps
pwd
ls /app
exec path_test
exec args_test one two
exec fs_test
exec elf_demo
exec scheduler_test
```

---

## Roadmap

### Near-term

The next major target is real runnable child process preparation and cooperative switch readiness:

- process records fully owned by the process table;
- scheduler queue validation;
- real CPU context ownership;
- prepared processes becoming ready only when correctly initialized;
- `yield` selecting a candidate without pretending a switch happened before save/restore exists.

### Mid-term

- stronger userspace stdin support;
- more complete terminal runtime;
- GUI services outside the kernel;
- better window management;
- richer libdunit helpers;
- persistent filesystem foundation.

### Long-term

- disk-backed filesystem;
- networking;
- ACPI;
- SMP;
- userspace desktop services;
- a real lightweight Dunit desktop environment.

---

## Philosophy

Dunit favors honest engineering over fake demos. A missing feature should be represented as missing. A process that has not run should not report success. A scheduler that cannot switch yet should not pretend to multitask.

That constraint makes the system slower to fake, but easier to grow into something real.
