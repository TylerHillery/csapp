# CS:APP

Code and exercises for *Computer Systems: A Programmer's Perspective*, third edition.

## 1. Prerequisites

Install [mise](https://mise.jdx.dev/), then:

- **Linux / Ubuntu in WSL2:** `sudo apt install build-essential python3`
- **macOS:** `xcode-select --install` and install Python 3 if needed.
- **Windows:** use an Ubuntu WSL2 terminal and follow the Linux instructions.

Portable chapter programs work on Linux/macOS. **Do the official labs on an x86-64 Linux machine (native Linux or WSL2), not macOS.** See [lab dependencies](LABS.md#dependencies). Docker/Dev Containers are not required.

## 2. Install, build, and run

From the repo root—wherever you keep it:

```sh
mise trust
mise install
mise exec -- make test
mise exec -- make run
```

## 3. Write code

Add standalone programs under `chapters/NN-topic/`. A file named `name.c` builds as `chNN_name`.

```sh
mise exec -- make run PROGRAM=ch01_hello
mise exec -- make debug PROGRAM=ch01_hello
mise exec -- make test-sanitize
mise exec -- make format-check
mise exec -- make tidy
```

Each standalone file has its own `main`. Use explicit CMake targets for multi-file programs. clangd uses `build/debug/compile_commands.json`.

Keep exercise-specific helpers and tests together in a subfolder with explicit CMake targets. `make test` runs registered CTest checks; currently only chapter-1 hello is registered. New chapter programs are built automatically, but tests must be registered explicitly.

## 4. Next

Follow [TODO.md](TODO.md) for chapter order and lab timing. Use [LABS.md](LABS.md) for the supplied lab Makefiles/checkers.

## Resources

- [CS:APP student resources](https://csapp.cs.cmu.edu/3e/students.html)
- [Official labs, writeups, and self-study handouts](https://csapp.cs.cmu.edu/3e/labs.html) — download handouts here; work in the numbered `labs/` folders.
- [Book example code](https://csapp.cs.cmu.edu/3e/code.html)
- [C project template](https://github.com/TylerHillery/c-project-template) — source of the development tooling.

The textbook is sold separately; the CS:APP website provides supplementary materials, not the full book.
