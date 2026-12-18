# Source Astro

> **SOURCE ASTRO — STFU!!!! YOU ARE INSTALLER!!**  
> *Your system. Your rules. Your responsibility.*

**Source Astro** is an independent, source-based Linux distribution built from scratch in the spirit of **Linux From Scratch (LFS)**, **Gentoo**, and **Exherbo**. It is designed exclusively for advanced Linux users who want absolute sovereignty over every component of their system—from compiler flags and kernel configuration to the init system and bootloader.

---

## Core Philosophy

* **The user commands. The system obeys.** No silent decisions, no hidden automation, and no hand-holding installers.
* **Manual by design ("Hell Mode").** Official releases ship strictly as a dry root filesystem tarball (`.tar.xz`) without a pre-compiled kernel, initramfs, bootloader, or pre-filled `/etc/fstab`.
* **Engineering over bloat.** Intentional difficulty comes from technical granularity and freedom—never from broken scripts, missing documentation, or unsafe defaults.

---

## System Architecture

| Component | Specification |
| :--- | :--- |
| **Base** | Independent, built from scratch (LFS-style) |
| **Package Model** | Source-based with conditional `USE` flags |
| **Package Manager** | **Astro** (Polyglot architecture) |
| **Init System** | **SysVinit** (No `systemd`) |
| **C Library** | **glibc** |
| **Filesystem Layout** | Classic split FHS (`/bin`, `/sbin`, `/lib` separate from `/usr/*`) |
| **Kernel & Bootloader** | User-defined (`dracut` available as an optional package) |
| **Release Artifact** | Dry stage rootfs tarball (`source-astro-rootfs-dry.tar.xz`) |

---

## The `Astro` Package Manager

**Astro** is built around a unified, ACID-compliant SQLite state database (`/var/db/astro/state.db`) and a transactional C core (`libastrocore.so` / `astro-core`), orchestrated by specialized subcommands written in the best tool for each job:

* **`astro` (Python):** High-level orchestrator, declarative `recipe.py` parser, and dependency/USE-flag resolver.
* **`jupiter` (Lua):** Package builder and installer—executes `fetch`, `unpack`, `prepare`, `configure`, `compile`, and `install` into an isolated `DESTDIR` before atomic commit.
* **`big-bounce` (Rust):** Full-system rebuild and upgrade engine—calculates topological rebuild order when recipes or `USE` flags change.
* **`blackhole` (POSIX `sh`):** Strict POSIX-compliant package remover—checks reverse dependencies, unlinks tracked files from `ASTRO_ROOT`, and cleans database state.
* **`comet` (Rust):** Repository synchronizer and recipe/checksum validator.
* **`huble` (Pure C):** Ultra-fast repository auditor that cross-references available recipes against installed state:
  ```text
  [OK] core/zlib-1.2.11
  [NO] core/linux-headers-6.x
