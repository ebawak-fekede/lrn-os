# lrn-os

Working dir for *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau, v1.10, free at [ostep.org](https://ostep.org)).

Annotations live in the PDF in Zotero — this folder is only for things you **run**: the book's examples, homework simulators, and projects. The book's whole thesis is that you learn OS by running real code, so everything here should build and execute.

The book is organized around three pieces: **virtualization → concurrency → persistence** (concurrency comes last on purpose).

## Layout

```
lrn-os/
├── homework/    # per-chapter homework simulators (ostep-homework)
├── code/        # clone of ostep-code — the book's example programs
└── projects/
    ├── systems/ # systems-programming projects (C / UNIX basics)
    └── xv6/     # xv6 kernel projects
```

## Setup

Toolchain: `gcc`, `qemu`, `strace` are on the system; `make`, `gdb`, `valgrind` were added to `modules/nixos/workstation-packages.nix` in `~/.config/nixos-config` (run `sudo nixos-rebuild switch --flake ~/.config/nixos-config#palefire` to activate).

Cloned (shallow) into place:

```sh
git clone --depth 1 https://github.com/remzi-arpacidusseau/ostep-homework homework
git clone --depth 1 https://github.com/remzi-arpacidusseau/ostep-code code
git clone --depth 1 https://github.com/remzi-arpacidusseau/ostep-projects projects/_upstream
```

## How to work through it

- **Examples** (`code/`): type them up yourself and run them — the book explicitly asks this. Each chapter's code is a self-contained directory with a `Makefile`-less simple build; run with `gcc file.c && ./a.out`.
- **Homework** (`homework/`): each chapter has a simulator, e.g. `./sched-sim --python --cores 2 --seed 42`. Same seed = same problem, new seed = new problem; most support `--solve` when you're stuck. Do these after each chapter.
- **Projects** (`projects/_upstream/`): two tracks — *C/Linux* (learn low-level C/UNIX) and *xv6* (hack in a real MIT kernel). Pick **C/Linux first** if your C is rusty, then xv6. Project descriptions live in each project dir's `README.md` (e.g. `initial-utilities/wcat/README.md`); xv6 tool setup is in `projects/_upstream/INSTALL-xv6.md`.
- **Testing**: each project ships a `test-*.sh` script backed by the shared framework in `projects/_upstream/tester/`. Typical loop: `gcc -o wcat wcat.c -Wall && ./test-wcat.sh` → prints `test 1: passed ...`. Not every project has tests yet — check the dir.
