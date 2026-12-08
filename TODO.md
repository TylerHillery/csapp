# CS:APP Reading and Practice

Recommended third-edition sequence—not a course-imposed schedule. All study remains unchecked.

## Start here

- [ ] Set up an x86-64 Linux environment for the labs; see [LABS](LABS.md#dependencies).
- [x] Build and run chapter-1 hello.

## Chapter → practice → lab

- [ ] **1: A Tour of Computer Systems** → `chapters/01-tour/`. Compile, run, and inspect the compilation stages; no major lab.
- [ ] **2: Representing and Manipulating Information** → `chapters/02-representation/`. Do practice questions and selected coding problems → **Data Lab**, including the floating-point material.
- [ ] **3: Machine-Level Representation** → `chapters/03-machine-code/`. Compile small C snippets to assembly; practice GDB → **Bomb Lab** → **Attack Lab** after the stack/buffer-overflow sections.
- [ ] **4: Processor Architecture** → `chapters/04-architecture/` → **Architecture Lab**: Part A after Y86-64, Part B after SEQ, Part C after PIPE.
- [ ] **5: Optimizing Program Performance** → `chapters/05-optimization/`. Measure one change at a time; revisit after caches.
- [ ] **6: Memory Hierarchy** → `chapters/06-memory-hierarchy/` → **Cache Lab**. **Performance Lab is optional** after chapters 5–6; use real x86 hardware for meaningful timing.
- [ ] **7: Linking** → `chapters/07-linking/`. Build a small multi-file program and inspect symbols/static/shared linking; no separate core lab.
- [ ] **8: Exceptional Control Flow** → `chapters/08-exceptional-control-flow/` → **Shell Lab** after processes, signals, and job control.
- [ ] **9: Virtual Memory** → `chapters/09-virtual-memory/` → **Malloc Lab**.
- [ ] **10: System-Level I/O** → `chapters/10-system-io/`. Practice descriptors and robust I/O; preparation for Proxy.
- [ ] **11: Network Programming** → `chapters/11-network-programming/` → start **Proxy Lab** with sequential forwarding.
- [ ] **12: Concurrent Programming** → `chapters/12-concurrency/` → finish **Proxy Lab** concurrency and caching.

## Repeat per chapter

Read → answer practice questions before checking → write/run selected examples → do the mapped lab → explain the main ideas without the book. Record only useful mistakes/answers alongside your code; add a chapter note only when it helps.

Labs can take several sessions. Read their supplied README and [official writeup](https://csapp.cs.cmu.edu/3e/labs.html) before coding. Do not collect public solutions; use the supplied checkers for feedback. An instructor's assigned handout/order takes precedence over this self-study plan.
