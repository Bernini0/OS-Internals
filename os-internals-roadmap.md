# OS Internals & Hypervisor Roadmap — Day-by-Day Checklist

Skips: basic C syntax, common DSAs. Where a topic needs background you don't have, a "primer" pointer is given — read/watch just enough to unblock the project, then move on.

Total: ~13 weeks (adjust pace as needed — treat each "day" as a session, not literally 24 hours).

**Machine plan:** Phases 1–2 on your Apple Silicon MacBook (Linux VM via UTM). Phase 3 onward on your Ubuntu desktop, since KVM needs a real Linux host with working virtualization extensions — this is unreliable-to-unsupported when nested inside a VM on Apple Silicon.

- [ ] **Day 0 (setup)** — Install **UTM** on the MacBook. Create an Ubuntu ARM64 VM (use the ARM64 server or desktop ISO — not x86, it'll be far slower emulated). Give it a few CPU cores and 4–8GB RAM. Verify basic dev tools work: `gcc`, `make`, `git`, `qemu-system-x86_64` (for booting your toy OS in Phase 2 — this is QEMU *emulating* x86, not KVM, so it works fine here). Do all of Phase 1–2 inside this VM.
- [ ] **Day 49.5 (machine switch)** — Before starting Phase 3, move to the Ubuntu desktop. Verify KVM is actually usable: run `kvm-ok` (install via `sudo apt install cpu-checker`) or check that `/dev/kvm` exists and is accessible (`ls -l /dev/kvm`). If virtualization is disabled, enable VT-x/AMD-V in BIOS first. Push all Phase 1–2 work from the MacBook VM to GitHub, then `git clone` it onto the desktop to continue.

---

## PHASE 1 — Systems C & Unix Fundamentals (Days 1–14)

Goal: go from "knows C syntax" to "thinks in memory, processes, and syscalls."

- [ ] **Day 1** — Primer: how memory is laid out (stack, heap, .data, .bss, .text). Read one short article on process memory layout. Set up your dev environment (Linux VM or WSL2 — you need real Linux, not just a container).
- [ ] **Day 2** — Learn `sbrk`/`mmap` basics. Read man pages for both. Write a program that grows the heap manually with `sbrk` and prints addresses.
- [ ] **Day 3–5** — **Project 1: Build your own `malloc`/`free`.** Implement a free-list allocator. Day 3: single free-list, first-fit. Day 4: add `free()` with coalescing of adjacent blocks. Day 5: test against `strdup`/linked-list-heavy programs, fix bugs.
- [ ] **Day 6** — Primer: `fork`, `exec`, `wait`, process states. Read man pages for `fork(2)`, `execve(2)`, `waitpid(2)`.
- [ ] **Day 7** — Write a minimal shell that can run one command using `fork`+`exec`+`wait`.
- [ ] **Day 8** — Add pipe support (`pipe(2)`, `dup2(2)`) to your shell — chain two commands with `|`.
- [ ] **Day 9** — Add I/O redirection (`>`, `<`) to your shell.
- [ ] **Day 10** — Primer: signals (`SIGINT`, `SIGCHLD`, `SIGTSTP`). Add job control (Ctrl-Z, background jobs with `&`) to your shell.
- [ ] **Day 11** — Primer: file descriptors vs `FILE*`, how the kernel tracks open files (file table, inode table). Read one article on this.
- [ ] **Day 12** — Polish your shell: handle edge cases, add a couple built-ins (`cd`, `exit`). This is now a portfolio piece — push to GitHub.
- [ ] **Day 13** — Primer: virtual memory, paging, page tables (conceptual only — you'll implement this in Phase 2). Watch one solid explainer video.
- [ ] **Day 14** — Buffer week: catch up, fix bugs in Project 1/2, write a README for both projects.

---

## PHASE 2 — Write Your Own OS (Days 15–49)

Goal: implement — not just read about — boot, interrupts, paging, and a basic kernel.

Primary resource: **"Writing an OS in Rust" by Philipp Oppermann** (if open to Rust — it's very hands-on and modern) OR **OSDev.org Bare Bones + Meaty Skeleton tutorials** (pure C, more traditional). Pick one track and stay in it; don't split effort.

### Track A: Bare Bones OS (C)

- [ ] **Day 15** — Primer: what a bootloader does, BIOS vs UEFI basics (just enough to understand what GRUB is doing for you). Set up cross-compiler toolchain (`i686-elf-gcc`) per OSDev instructions.
- [ ] **Day 16–17** — Follow "Bare Bones": boot a kernel that prints to VGA text mode. Get "Hello World" from your own kernel via QEMU.
- [ ] **Day 18** — Primer: the Global Descriptor Table (GDT) — what segmentation is, why x86 needs it. Implement a basic GDT.
- [ ] **Day 19–20** — Primer: interrupts and exceptions (IDT, ISRs). Implement the Interrupt Descriptor Table; handle a CPU exception (e.g. divide-by-zero) and print a message instead of crashing.
- [ ] **Day 21** — Implement the PIC (Programmable Interrupt Controller) remapping and handle the timer interrupt (IRQ0).
- [ ] **Day 22** — Handle keyboard interrupts (IRQ1) — read scancodes and echo characters to screen.
- [ ] **Day 23** — Buffer/debug day. Get comfortable with QEMU + GDB debugging a kernel (this skill matters a lot later).
- [ ] **Day 24–26** — Primer: physical vs virtual memory, page tables, `CR3`. Implement a physical memory manager (bitmap or free-list of physical frames).
- [ ] **Day 27–29** — Implement paging: set up page tables, enable paging, map kernel to higher-half. This is the hardest chunk so far — budget extra time.
- [ ] **Day 30** — Implement a kernel heap allocator (reuse your Phase 1 malloc logic, adapted for kernel space).
- [ ] **Day 31–32** — Primer: what a "process" means at the kernel level (vs the OS-level abstraction you used in Phase 1). Implement basic multitasking — a simple round-robin scheduler switching between two kernel tasks.
- [ ] **Day 33–34** — Primer: user mode vs kernel mode, syscalls, `ring 0` vs `ring 3`. Implement a transition to user mode and a basic syscall interface (e.g. a `write` syscall).
- [ ] **Day 35** — Buffer/debug week continues if needed. Otherwise start reading ahead on filesystems.

### xv6 Labs (Days 36–49) — MIT 6.1810

Switch to reading + modifying a *real* (teaching) OS instead of building from scratch. This reinforces everything above in a more realistic codebase.

- [ ] **Day 36** — Set up xv6-riscv, get it booting in QEMU. Read the xv6 book chapters 0–1 (skim, don't deep-read — you'll learn by doing the labs).
- [ ] **Day 37–38** — Lab: Utilities (write a few xv6 userspace programs — gets you comfortable with the codebase and build system).
- [ ] **Day 39–41** — Lab: System calls (add a new syscall end-to-end — trap, kernel handler, user wrapper). This directly reinforces Day 33–34.
- [ ] **Day 42–44** — Lab: Page tables (inspect and modify xv6's paging code, implement a feature like a user-space page table printer). Reinforces Day 27–29.
- [ ] **Day 45–47** — Lab: Traps (implement a system call that triggers a page fault or handle an alarm/interrupt feature). Reinforces Day 19–21.
- [ ] **Day 48–49** — Lab: Scheduling (modify xv6's scheduler — e.g. implement a different scheduling policy). Reinforces Day 31–32. Push all xv6 lab work to GitHub with writeups.

---

## PHASE 3 — Virtualization (Days 50–74)

*Do this phase on the Ubuntu desktop — KVM needs a real Linux host.*

Goal: understand what a hypervisor actually does mechanically — this is the Nitro-relevant core.

- [ ] **Day 50** — Primer: what "virtualization" means technically — trap-and-emulate, VCPUs, guest vs host memory. Read Intel VT-x or AMD-V overview (just the concepts, not the full manual).
- [ ] **Day 51** — Primer: the KVM API model (`/dev/kvm`, VM fds, VCPU fds, `ioctl` calls). Read the kernel's `Documentation/virt/kvm/api.rst` intro sections.
- [ ] **Day 52–53** — Follow a "KVM hello world" tutorial (search this exact phrase — several good ~300-line C walkthroughs exist). Get a minimal guest (a few bytes of real-mode assembly) running inside your own hypervisor.
- [ ] **Day 54–55** — Extend it: set up guest memory with `mmap`, load a slightly bigger guest program, step through VM exits in GDB to see what's happening.
- [ ] **Day 56–57** — Implement handling of a VM exit — e.g. trap an `out` instruction from the guest and print what it sent (a basic virtual serial port).
- [ ] **Day 58** — Primer: how a real hypervisor boots a full guest OS (vs your toy real-mode blob) — protected mode setup, loading a kernel image. Read about the Linux "boot protocol" briefly.
- [ ] **Day 59–60** — Buffer/polish. Push your toy hypervisor to GitHub with a clear README explaining VM exits, memory setup, and what you learned.
- [ ] **Day 61** — Primer: what Firecracker is and why AWS built it (microVMs vs containers vs full VMs — read the Firecracker design doc / launch blog post).
- [ ] **Day 62–63** — Clone Firecracker, build it, run a guest VM with it following their official quickstart.
- [ ] **Day 64–66** — Read Firecracker's source: trace the boot path from `main` to guest execution. Identify where it does what your toy hypervisor did on Day 52–57 — map the concepts explicitly (write notes).
- [ ] **Day 67–69** — Read Firecracker's device model (virtio-net, virtio-block). Primer: what virtio is and why it's the standard for paravirtualized devices.
- [ ] **Day 70–72** — Attempt a small modification or feature addition to Firecracker (even a config option or metric). This is a real open-source contribution attempt — expect it to take longer than planned.
- [ ] **Day 73–74** — If Day 70–72 didn't land as a merged PR, pivot to Cloud Hypervisor or QEMU and find a small, well-scoped bug ("good first issue" tags) to fix instead. Submit it.

---

## PHASE 4 — Networking Depth & Kernel Contribution (Days 75–90)

Goal: cover the networking-offload side (relevant to Nitro's ENA work) and get a real kernel-adjacent contribution on your record.

- [ ] **Day 75** — Primer: Ethernet/IP/TCP header structure (just enough to parse bytes, not full RFC study).
- [ ] **Day 76–77** — **Project: raw packet sniffer.** Use raw sockets (`AF_PACKET` on Linux) to capture and parse Ethernet + IP + TCP headers yourself — print source/dest, ports, flags.
- [ ] **Day 78** — Primer: what a virtual switch / bridge does (Linux bridge, `veth` pairs, network namespaces).
- [ ] **Day 79–81** — **Project: minimal virtual switch.** Using Linux network namespaces + `veth` pairs, wire up two "containers" and write a small userspace program that bridges packets between them (even just a naive copy loop is fine — the point is understanding the data path).
- [ ] **Day 82** — Primer: what SR-IOV and hardware offload mean (conceptually — this is exactly what Nitro cards do for networking).
- [ ] **Day 83** — Read AWS's public material on the Nitro System (their re:Invent talks / blog posts) — now that you have the mechanical background, this should actually make sense in detail.
- [ ] **Day 84–86** — Find and attempt a small Linux kernel contribution: start with `Documentation/` fixes or a `drivers/` bug from the kernel's "easy" bug tracker (kernelnewbies.org has a list of good first bugs). Submit a patch via the proper mailing-list workflow (this workflow itself is a learnable skill and a strong signal).
- [ ] **Day 87** — Write up everything: a single README/portfolio page linking your malloc, shell, toy OS, xv6 labs, toy hypervisor, Firecracker/QEMU contribution, packet sniffer, and kernel patch.
- [ ] **Day 88–90** — Buffer. Fill in any project that's unfinished, polish READMEs (this matters more than people think for this niche — reviewers skim), and do 2–3 mock interview questions on OS/virtualization fundamentals to test what actually stuck.

---

## Quick reference: primers to look up as you go
- Process memory layout (stack/heap/data/bss)
- `fork`/`exec`/`wait`/signals
- File descriptors and the kernel's file/inode tables
- Segmentation (GDT) and interrupts (IDT/ISR) on x86
- Physical vs virtual memory, page tables, `CR3`
- Ring 0 vs ring 3, syscalls
- Intel VT-x / AMD-V, VM exits, VCPUs
- The KVM API (`/dev/kvm`, ioctls)
- virtio and paravirtualized devices
- SR-IOV / hardware offload (Nitro-relevant)
- Linux network namespaces, `veth`, bridges

## Notes on pacing
- If a day's task isn't done, don't skip ahead — systems programming compounds; gaps here bite you later.
- Debugging with GDB + QEMU (Day 23) is a skill in itself — don't rush past it.
- The hardest stretch is Days 27–34 (paging + user mode) and Days 70–74 (real open-source contribution). Budget slack there first if you fall behind.
