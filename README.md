# ELL305 — Computer Architecture Term Paper

**Memory Hierarchy and Parallel Processor Design: Caches, Pipelining, and Cache Coherence**

| | |
|---|---|
| **Course** | ELL305 — Computer Architecture |
| **Department** | Department of Electrical Engineering, IIT Delhi |
| **Author** | Kuldeep Bhardwaj |
| **Program** | B.Tech Electrical Engineering |
| **Email** | Kuldeep.Bhardwaj.ee318@ee.iitd.ac.in |
| **Date** | 17 November 2023 |
| **Length** | 96 pages (10 chapters + appendices A–K) |
| **Paper** | `ELL305_Term_Paper.pdf` |

---

## About this repository

This repository hosts the term paper submitted for the course **ELL305 — Computer Architecture** at the Indian Institute of Technology Delhi. The paper is a comprehensive study of how **cache design, pipeline organization, and cache-coherence mechanisms interact** to determine the performance and scalability of a multicore processor.

It combines:

1. **Analytical modelling** — AMAT, CPI, the CPU performance equation, Amdahl's and Gustafson's laws, directory storage overhead, coherence traffic per lock hand-over.
2. **Custom simulators** — a set-associative cache simulator, an MSI/MESI coherence simulator, and a stride-prefetcher simulator (all written in Python).
3. **Real-hardware benchmarks** — a false-sharing benchmark and a spinlock benchmark run in C/pthreads on a Dell Vostro 5471 laptop (Intel Core i7-8550U, 4 cores / 8 threads, Windows 11).

---

## What the paper covers

The paper follows Chapters 9–12 of *Basic Computer Architecture* (Sarangi, v3.09) and extends beyond it with Hennessy & Patterson, Culler–Singh–Gupta, Sorin–Hill–Wood, and Adve–Gharachorloo.

| Chapter | Topic |
|---|---|
| **1. Introduction** | The memory wall, multicore transition, research question, scope and objectives |
| **2. Processor Design Fundamentals** | Datapath & control, single-/multi-cycle designs, performance equation (IC × CPI × clock), ISA, power/cost trade-offs |
| **3. Pipelining Techniques** | Five-stage pipeline, hazards (structural/data/control), forwarding, load-use hazard, branch prediction (static, dynamic, 2-bit saturating counter, correlating/tournament), superscalar & out-of-order execution, depth vs. width trade-offs |
| **4. Memory Hierarchy Design** | Locality, cache organization & address mapping, AMAT, the three Cs (compulsory/capacity/conflict), replacement & write policies, victim cache, non-blocking caches & MLP, prefetching, multi-level hierarchies & inclusion |
| **5. Virtual Memory & Prefetching** | Paging, multi-level page tables (4-level walk for 48-bit VA), TLB, virtually-indexed physically-tagged caches, page faults, hardware/software prefetching |
| **6. Parallel Processor Architectures** | Flynn's taxonomy, SMP/UMA, NUMA, multicore chips, interconnection networks (bus/mesh/torus), speedup limits, roofline model |
| **7. Cache Coherence** | MSI / MESI / MOESI snooping protocols, directory protocols, snooping vs. directory, hybrid/hierarchical designs, token coherence, verification |
| **8. Memory Consistency & Synchronization** | Sequential consistency & litmus tests, store buffer, TSO, relaxed models, C11 atomics & fences, DRF, spinlocks (test-and-set, test-and-test-and-set, ticket, queue locks), barriers |
| **9. Integrated Performance Study** | Six experiments (A–F) testing analytical models against simulators and real hardware |
| **10. Conclusion** | Summary of findings |

### Appendices:

| Appendix | Description |
|:---:|---|
| A | Turnitin Plagiarism Report |
| B | Readability Indices |
| C & F | Derivations |
| D | Cache Simulator Code |
| E | Project Plan (10 Aug – 17 Nov 2023) |
| G | MESI/MSI Simulator |
| H | Stride Prefetcher Simulator |
| I | False-Sharing Benchmark |
| J | Spinlock Benchmark |
| K | Raw Experimental Output |
| — | Glossary |
| — | Index |
---

## What I built (the hands-on work)

### Simulators (Python)

| Simulator | Appendix | What it does |
|---|---|---|
| Set-associative cache simulator | D | Models cache sets, LRU/FIFO/random replacement, counts hits/misses; includes sanity tests (re-access, LRU order, working set, sweep over 2× capacity, conflict workload) |
| MSI / MESI coherence simulator | G | Simulates snooping coherence on a shared bus; stress-tested; measures MSI vs. MESI bus transactions and cache-line ping-pong |
| Stride prefetcher simulator | H | Detects constant-stride streams, prefetches upcoming lines, reports miss rate, prefetch count and accuracy |

### Benchmarks (C + pthreads, real hardware)

| Benchmark | Appendix | What it measures |
|---|---|---|
| False-sharing benchmark | I | Four threads each increment their own counter 50M times; compares counters packed in one 64-byte cache line vs. each padded to its own line |
| Spinlock benchmark | J | Spinlock implementations for measuring coherence traffic of lock hand-overs |

---

## Key experimental results (Chapter 9)

| # | Experiment | Question | Tool | Result |
|---|---|---|---|---|
| **A** | Associativity | Does associativity change miss rate? | Cache simulator (App. D) | Conflict workload: miss rate **1.0** at 1–2 ways, **0.01** at 4–8 ways (matches prediction exactly) |
| **B** | MSI vs. MESI | How much traffic does the E state save? | Coherence simulator (App. G) | 4 cores × 1000 private lines: **MSI = 8000**, **MESI = 4000** transactions — MESI halves traffic |
| **C** | Ping-pong | How costly is sharing one line? | Coherence simulator (App. G) | Shared line: **2000** transactions vs. separate lines: **2** — a 1000× gap that grows linearly (O(n) vs O(1)) |
| **D** | Stride prefetching | How much can a prefetcher remove? | Prefetcher simulator (App. H) | Baseline miss rate 1/16 = 0.0625 → with prefetching **2×10⁻⁵**, accuracy **1.0**; AMAT drops from **7.25** to **1.00 cycle** |
| **E** | False sharing (real HW) | How slow is false sharing? | C/pthreads benchmark (App. I) | Shared line median **3.542 s** vs. padded lines **0.351 s** — **≈11.8× slowdown** with no actual data sharing |
| **F** | Spinlocks | Predicted lock hand-over traffic | Traffic model (Ch. 8, not measured) | Predicts coherence traffic growth per lock hand-over for waiting threads |

### Experimental Platform

The experiments were conducted on a **Dell Vostro 5471 laptop** equipped with an **Intel Core i7-8550U** processor (Kaby Lake R, 1.8 GHz base frequency and up to 4.0 GHz turbo frequency). The system configuration and software environment are summarized below.

| **Category** | **Specification** |
|---|---|
| **System** | Dell Vostro 5471 |
| **Processor** | Intel Core i7-8550U (Kaby Lake R) |
| **Clock Frequency** | 1.8 GHz (base) / 4.0 GHz (turbo) |
| **CPU Configuration** | 4 physical cores / 8 hardware threads |
| **L1 Data Cache** | 32 KB per core, 8-way set associative, 64-byte cache lines |
| **L2 Cache** | 256 KB per core |
| **L3 Cache** | 8 MB shared |
| **Main Memory** | 16 GB RAM |
| **Operating System** | Windows 11 Home |
| **C Compiler** | GCC 14.2.0 (MinGW-w64/MSYS2) |
| **Compiler Flags** | `-O2 -pthread` |
| **Python Version** | 3.10.11 |
| **Execution Environment** | Native hardware (not a virtual machine) |
---

## Repository contents

```
ELL305_Term_Paper.pdf   # The full 96-page term paper
README.md               # This file
```

The paper itself contains all derivations, simulator source code (Appendices D, G, H), benchmark source code (Appendices I, J), raw experimental output (Appendix K), the project schedule (Appendix E), the TurnItIn similarity summary (Appendix A), readability indices (Appendix B), and a glossary/index.

---

## How to navigate the paper

- **Start with Chapter 1** for the motivation, research question, and a table mapping course-text chapters to this paper's chapters.
- **Chapters 2–8** give the core computer-architecture material (pipelines, caches, virtual memory, multiprocessors, coherence, consistency).
- **Chapter 9** is the experimental core: each experiment states a model-based prediction *before* running, then compares it to simulator or hardware results.
- **Appendices D, G, H** contain the Python simulator code; **Appendices I, J** contain the C benchmark code; **Appendix K** reproduces the raw terminal output.

---

## Acknowledgements & references

I thank Prof. Sumantra Dutta Roy and Prof. Subrat Kar for guidance, and the course instructor for recommending *Basic Computer Architecture* by Smruti R. Sarangi [44]. Quantitative pipeline and cache detail draws on Hennessy & Patterson [22]; multiprocessor material on Culler, Singh & Gupta [12] and Sorin, Hill & Wood [49]; memory consistency on Adve & Gharachorloo [1]. The full bibliography is in the paper.

**Copyright:** All Intellectual Property Rights in this work belong to the Indian Institute of Technology Delhi (IIT Delhi). It was submitted as part of the requirements of ELL305 — Computer Architecture. Where material is cited or quoted, IPR belongs to the respective authors and publishers as identified in the bibliography.
