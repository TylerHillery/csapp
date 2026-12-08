# Lab Environment and Checks

Role: setup/check commands. [TODO](TODO.md) owns when to attempt each lab.

## Dependencies

**Do these labs on an x86-64 machine running Linux, natively or through WSL2.** macOS is for portable chapter exercises, not this lab workflow. The supplied binaries and some Makefiles also require 32-bit x86 support. On Ubuntu 22.04:

```sh
uname -m                   # must report x86_64
getconf LONG_BIT           # must report 64
sudo apt update
sudo apt install build-essential gcc-multilib gdb valgrind binutils file \
  python3 python2 perl flex bison tcl-dev tk-dev pkg-config curl ca-certificates
```

Use a fresh build directory when changing OS/compiler. Chapter programs use the pinned Clang/LLDB tooling; labs retain their supplied GCC/GDB flags.

## Getting handouts

Use the official self-study handouts linked in [README resources](README.md#resources), not instructor packages or solutions. Git retains selected student-editable files, not the complete handouts. On a fresh checkout, extract handouts separately, then copy missing support files into the numbered lab folders without replacing existing work. Architecture Lab also contains a nested `sim.tar` to extract.

## Work and check

Run these **inside the respective `labs/NN-name/` directory on x86 Linux**; read its README/writeup for requirements and options. Numbers follow the [recommended study order](TODO.md); Performance Lab is optional.

| Lab | Edit / start checking |
| --- | --- |
| `01-datalab` | `bits.c`; `make`, `./dlc bits.c`, `./btest`, then `./driver.pl`. Both legality and behavior matter. |
| `02-bomb` | Investigate the supplied `bomb` using GDB/objdump; keep your inputs in `answers.txt`. Self-study server notification is disabled. |
| `03-attack` | Follow the target writeup with GDB/objdump/`hex2raw`; use `./ctarget -q` and `./rtarget -q` to disable submission attempts. |
| `04-archlab` | Y86 files/HCL under `sim/`; read `archlab.pdf` and simulator guide. Start with the headless build below. |
| `05-cachelab` | `csim.c`, `trans.c`; `make`, `./test-csim`, `./test-trans -M 32 -N 32`, then `python2 driver.py`. Valgrind/Lackey required. |
| `06-perflab` | Optional: `kernels.c`; `make`, `./driver`. Use controlled relative timing comparisons. |
| `07-shell` | `tsh.c`; `make`, `make test01`, compare against `make rtest01`; progress through the supplied traces. |
| `08-malloc` | `mm.c`; `make`, `./mdriver -V -f short1-bal.rep`, then `short2-bal.rep`. Full default traces may require separate course material/configuration. |
| `09-proxy` | `proxy.c` and your helpers; `make`, then `./driver.sh`. Driver needs curl and local test servers. |

The old Data/Malloc Makefiles use `-m32`, hence multilib. Cache/Proxy drivers use Python 2; it is legacy compatibility inside the lab environment, not a recommendation for new code. Do not use `make handin`: those targets can point at obsolete course servers.

Headless Architecture Lab:

```sh
make -C sim GUIMODE= TKLIBS= TKINC=
```

If compiler compatibility issues appear, diagnose the exact failure rather than replacing student code.
