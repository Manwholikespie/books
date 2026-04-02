# Operating System Concepts — Reference

---

## Ch1 — Introduction

### OS Roles
- **Resource allocator**: manages CPU, memory, I/O devices, storage
- **Control program**: prevents errors, improper use
- **Kernel**: the one program always running; everything else is system program or application

### Storage Hierarchy
| Level | Technology | Speed | Volatility |
|-------|-----------|-------|-----------|
| Registers | CPU | fastest | volatile |
| Cache | SRAM | very fast | volatile |
| Main memory | DRAM | fast | volatile |
| SSD/disk | Flash/magnetic | slow | non-volatile |
| Optical/tape | optical/mag | slowest | non-volatile |

### Interrupt Mechanism
1. Device signals interrupt via bus
2. CPU transfers control to interrupt handler (via interrupt vector table)
3. Handler saves state, processes interrupt, restores state
4. **Interrupt vector**: table indexed by interrupt number → handler address
5. **Trap/exception**: software-generated interrupt (divide-by-zero, system call)

**Non-maskable interrupt (NMI)**: hardware error, cannot be disabled  
**Maskable interrupt**: can be disabled during critical sections

### DMA (Direct Memory Access)
- Device controller transfers data directly to/from memory without CPU per-byte involvement
- CPU sets up transfer (source, destination, length), then continues
- DMA controller raises interrupt on completion
- **Cycle stealing**: DMA takes bus cycles from CPU during transfer

### Symmetric Multiprocessing (SMP)
- All CPUs peer; each runs OS, user code
- **NUMA (Non-Uniform Memory Access)**: local memory fast, remote memory slow via interconnect
- Cache coherence: hardware ensures all CPUs see consistent memory

### Multiprogramming and Timesharing
- **Multiprogramming**: keep CPU busy by switching when job waits for I/O
- **Timesharing (multitasking)**: CPU switches frequently enough for interactive use
- Requires: CPU scheduling, memory management, spooling

### Dual-Mode Operation
- **User mode** vs. **kernel mode** (privileged)
- **Privileged instructions**: only executable in kernel mode (I/O, mode-switch, interrupt control)
- Mode bit in hardware; system call switches to kernel mode
- **Timer interrupt**: prevents runaway processes; OS reclaims control

### UIDs and GIDs
- Each user: **UID** (user-id), **GID** (group-id)
- Files and processes tagged with UID/GID for access control
- **setuid bit**: process runs with file owner's UID instead of caller's

---

## Ch2 — OS Structures

### System Calls
- Programming interface to OS services
- Typically accessed via API (POSIX, Win32) rather than directly
- **Parameter passing methods**:
  1. Registers (simplest, limited by register count)
  2. Block/table in memory; address in register
  3. Stack (pushed by program, popped by OS)

### System Call Categories
| Category | Examples |
|----------|---------|
| Process control | fork, exec, exit, wait |
| File management | open, read, write, close, seek |
| Device management | ioctl, read, write |
| Information maintenance | getpid, alarm, sleep |
| Communications | pipe, shmget, mmap, socket |

### OS Design Structures

**Monolithic (simple)**: all OS code in one large kernel; fast but difficult to maintain  
- Example: original UNIX, MS-DOS

**Layered**: OS divided into layers; layer N uses only layer N−1; clean but performance overhead  
- Example: THE system

**Microkernel**: minimal kernel (IPC, basic scheduling, memory); OS services in user-mode servers  
- Communication via message passing
- Easier to extend/port, more reliable; IPC overhead
- Example: Mach, QNX

**Hybrid**: combines approaches; monolithic kernel with modular additions  
- Example: Linux (monolithic + loadable modules), Windows XP (microkernel-inspired but monolithic)

**Modular kernel**: loadable kernel modules (LKMs); core kernel + dynamic modules  
- Example: Linux modules, Solaris

### Virtual Machines
- **Type 1 hypervisor** (bare metal): runs directly on hardware (VMware ESXi, Xen)
- **Type 2 hypervisor** (hosted): runs on OS (VMware Workstation, VirtualBox)
- Guest OS runs in user mode; VM traps privileged instructions to VMM
- Benefits: isolation, consolidation, easy OS development/testing

### DTrace (Dynamic Tracing)
- Instruments kernel and user code at runtime without recompilation
- Uses **probes** inserted at function boundaries
- Consumer programs: D scripts → compiled → run against kernel

---

## Ch3 — Processes

### Process Concept
- **Process**: program in execution; unit of work in OS
- **Components**: text (code), data (globals), heap (dynamic), stack (function calls, locals), PC, registers

### Process Control Block (PCB)
| Field | Content |
|-------|---------|
| Process state | running, ready, waiting, new, terminated |
| Program counter | address of next instruction |
| CPU registers | all register values |
| CPU scheduling info | priority, queue pointers |
| Memory management info | page tables, segment tables |
| Accounting info | CPU time, clock time, limits |
| I/O status | open files, I/O devices |

### Process States
```
new → admitted → ready → scheduler dispatch → running → exit → terminated
                  ↑                             |
                  ← I/O or event completion ← waiting ← I/O or event wait
                  ↑
                  ← interrupt
```

### Process Schedulers
| Scheduler | Function |
|-----------|---------|
| Long-term (job scheduler) | selects which processes enter ready queue; controls degree of multiprogramming |
| Short-term (CPU scheduler) | selects which ready process gets CPU; invoked frequently |
| Medium-term | swaps processes in/out of memory; reduces degree of multiprogramming |

**I/O-bound process**: mostly waiting for I/O; many short CPU bursts  
**CPU-bound process**: mostly computing; few long CPU bursts

### Context Switch
1. Save state of current process into PCB
2. Load state of next process from PCB
3. Pure overhead; no useful work done during switch
- Switch time: 1–1000 µs depending on hardware

### Inter-Process Communication (IPC)

**Shared Memory**:
- Processes map a common region of memory
- OS assistance only to establish region; then direct memory access
- Fast, low overhead; requires synchronization

**Message Passing**:
- `send(P, message)` / `receive(Q, message)`
- Direct (name processes explicitly) or indirect (via mailbox/port)
- Synchronous (blocking) or asynchronous (non-blocking)
- Buffering: zero capacity (rendezvous), bounded buffer, unbounded buffer

### Sockets
- Endpoint for communication: IP address + port number
- Types: TCP (connection-oriented, reliable), UDP (connectionless)
- Ports < 1024 well-known; ephemeral ports assigned dynamically

### Remote Procedure Calls (RPC)
- Client calls stub → stub marshals parameters → sends message to server
- Server stub unmarshals → calls function → marshals result → returns
- XDR (External Data Representation) handles machine-dependent data formats

### Pipes
- **Ordinary pipes**: unidirectional; require parent-child relationship
- **Named pipes (FIFOs)**: bidirectional; no parent-child required; persist in file system

---

## Ch4 — Threads

### Thread vs. Process
| | Thread | Process |
|-|--------|---------|
| Address space | shared within process | separate |
| Code/data/files | shared | separate |
| Registers/stack | separate | separate |
| Creation overhead | low | high |
| Communication | direct memory access | IPC |

### Threading Models
| Model | Mapping | Trade-off |
|-------|---------|-----------|
| Many-to-one | many user → 1 kernel | simple; one block blocks all; no true SMP |
| One-to-one | 1 user → 1 kernel | concurrency; overhead of kernel thread per user thread |
| Many-to-many | many user → many kernel | flexible; complex; user thread pool maps to kernel pool |
| Two-level | many-to-many + bound threads | allows priority threads to be bound |

### Pthreads (POSIX threads)
- `pthread_create(tid, attr, func, arg)` — create thread
- `pthread_join(tid, status)` — wait for thread
- `pthread_exit(status)` — exit current thread
- `pthread_mutex_lock/unlock` — mutual exclusion
- `pthread_cond_wait/signal` — condition variables

### fork/exec Semantics with Threads
- `fork()`: two behaviors — copy only calling thread, or copy all threads
- POSIX: most implementations copy only the calling thread
- `exec()`: replaces entire process including all threads

### Thread Cancellation
- **Asynchronous cancellation**: target thread terminated immediately; may leave resources
- **Deferred cancellation**: target checks at cancellation points; cleaner cleanup
- Pthreads: `pthread_cancel(tid)`; thread checks via `pthread_testcancel()`

### Thread Pools
- Create threads at startup; place in pool waiting for work
- Advantages: faster response (no creation delay), limits number of threads
- Java `ThreadPoolExecutor`; Windows thread pool API

### Thread-Specific Data
- Each thread needs its own copy of global variables (e.g., `errno`)
- Pthreads: `pthread_key_create`, `pthread_setspecific`, `pthread_getspecific`
- Java: `ThreadLocal<T>`

---

## Ch5 — CPU Scheduling

### CPU Scheduler Criteria
| Criterion | Goal |
|-----------|------|
| CPU utilization | maximize |
| Throughput | maximize |
| Turnaround time | minimize (submission to completion) |
| Waiting time | minimize (time in ready queue) |
| Response time | minimize (first response for interactive) |

### Scheduling Algorithms

**FCFS (First-Come First-Served)**:
- Non-preemptive; simple queue
- **Convoy effect**: short processes wait behind long; poor average waiting time

**SJF (Shortest Job First)**:
- Optimal average waiting time (provably)
- Non-preemptive or preemptive (**SRTF** — Shortest Remaining Time First)
- Cannot know actual burst length; must predict (exponential averaging):
  - τ_{n+1} = α·t_n + (1−α)·τ_n, where t_n = actual nth burst, τ_n = predicted

**Priority Scheduling**:
- Lower number = higher priority (typically)
- Preemptive or non-preemptive
- Problem: **starvation** — low-priority processes never run
- Solution: **aging** — gradually increase priority of waiting processes

**Round Robin (RR)**:
- Preemptive; time quantum q (typically 10–100 ms)
- Each process gets CPU for at most q; then preempted to back of queue
- Large q → FCFS; small q → overhead dominates
- Rule of thumb: 80% of CPU bursts should be shorter than q

**Multilevel Queue**:
- Multiple queues, each with own algorithm
- Processes assigned to queue permanently
- Scheduling between queues: typically preemptive priority

**Multilevel Feedback Queue**:
- Processes can move between queues
- Defined by: number of queues, algorithm per queue, promotion/demotion criteria, initial queue placement
- New processes → highest-priority queue; if uses full quantum → demoted
- Most general; most complex; most common in practice

### Multiprocessor Scheduling

**Processor affinity**: keep process on same CPU to exploit warm caches  
- Soft affinity: try same CPU; hard affinity: require same CPU  
- **NUMA**: affinity to memory as well as CPU

**Load balancing**:
- **Push migration**: overloaded CPU pushes tasks to idle CPUs
- **Pull migration**: idle CPU pulls tasks from overloaded queue

**Symmetric vs. Asymmetric multiprocessing**:
- **SMP**: all CPUs run scheduler independently (per-CPU queues or shared queue)
- **AMP**: one master CPU schedules, others just execute

### Real-World Schedulers

**Solaris**: multilevel priority; 170 priority classes; real-time > system > time-sharing; dispatch table per class

**Windows XP**: 32-level priority (16–31 real-time, 0–15 variable); dynamic priority boosts on I/O completion and foreground window; quantum varies by class

**Linux 2.6 O(1) scheduler**:
- Two priority arrays per CPU: active, expired
- Bitmap finds highest-priority non-empty queue in O(1)
- Nice range 100–140 + real-time 0–99
- Dynamic priority adjusted by interactivity (sleep ratio)
- Higher priority → longer time quantum
- When active exhausted, swap active/expired arrays

---

## Ch6 — Process Synchronization

### Race Condition
- Multiple processes access shared data concurrently; outcome depends on execution order
- Solution: ensure only one process at a time modifies shared data (**critical section**)

### Critical Section Requirements
1. **Mutual exclusion**: only one process in critical section at a time
2. **Progress**: if no process in critical section and some want to enter, selection cannot be postponed indefinitely
3. **Bounded waiting**: bound on number of times other processes can enter after a process requests entry

### Peterson's Solution (software, 2 processes)
```
// Process i (j = 1−i)
flag[i] = true;
turn = j;
while (flag[j] && turn == j);  // busy wait
// critical section
flag[i] = false;
```
- Requires: shared `turn` and `flag[]`; works on sequentially consistent memory

### Hardware Primitives

**TestAndSet**:
```
boolean TestAndSet(boolean *target) {
    boolean rv = *target;
    *target = true;
    return rv;
}
// Acquire lock:
while (TestAndSet(&lock));  // spin
```

**Compare-and-Swap (CAS)**:
```
int CAS(int *value, int expected, int new_value) {
    if (*value == expected) { *value = new_value; return expected; }
    return *value;
}
```

**Bounded waiting mutual exclusion with TestAndSet**: maintain `waiting[]` array; on exit, scan for next waiting process.

### Semaphores
- **Counting semaphore**: integer S; `wait(S)` decrements, blocks if S < 0; `signal(S)` increments, wakes blocked process
- **Binary semaphore (mutex)**: S ∈ {0,1}
- Operations must be atomic

**Busy-wait implementation** (spinlock): wastes CPU; acceptable for short critical sections on multiprocessors  
**Blocking implementation**: process placed on semaphore wait queue; `signal()` removes one

**Deadlock**: two processes each waiting for semaphore the other holds  
**Priority inversion**: low-priority process holds lock needed by high-priority process

### Monitors
- High-level synchronization construct; at most one process active inside monitor at a time
- **Condition variables**: `x.wait()` (suspend calling process), `x.signal()` (resume one suspended process)
- **Signal and wait** vs. **signal and continue**: on signal, either signaler waits or signaled process waits
- Mesa semantics (signal and continue): use `while` not `if` for condition check after wakeup

### Classical Synchronization Problems

**Bounded Buffer (Producer-Consumer)**:
- Semaphores: `mutex = 1`, `empty = n`, `full = 0`
- Producer: `wait(empty)`, `wait(mutex)`, add item, `signal(mutex)`, `signal(full)`
- Consumer: `wait(full)`, `wait(mutex)`, remove item, `signal(mutex)`, `signal(empty)`

**Readers-Writers**:
- Multiple readers simultaneously; writers exclusive
- First readers-writers: readers never wait for readers → writer starvation possible
- Second readers-writers: writer has priority → reader starvation possible

**Dining Philosophers**:
- 5 philosophers, 5 chopsticks; need 2 to eat
- Solutions: allow at most 4 philosophers at table; asymmetric pickup; monitor with state tracking

---

## Ch7 — Deadlocks

### Necessary Conditions (all four must hold)
1. **Mutual exclusion**: resource held non-sharably
2. **Hold and wait**: process holds resource while waiting for another
3. **No preemption**: resources only released voluntarily
4. **Circular wait**: P0 waits for P1, P1 waits for P2, ..., Pn waits for P0

### Resource-Allocation Graph
- Nodes: processes (circles), resources (squares with dots for instances)
- **Request edge**: Pi → Rj
- **Assignment edge**: Rj → Pi
- **No cycle → no deadlock**
- **Cycle with single-instance resources → deadlock**
- **Cycle with multi-instance resources → possible deadlock (not guaranteed)**

### Deadlock Handling Strategies

**Prevention** (eliminate one of four conditions):
| Condition | Prevention Method |
|-----------|------------------|
| Mutual exclusion | use sharable resources where possible |
| Hold and wait | require all resources at once, or release before requesting more |
| No preemption | preempt resources (suitable only for stateable resources) |
| Circular wait | impose total ordering on resource types; request in increasing order |

**Avoidance** (require extra information):
- **Safe state**: exists a sequence in which all processes can complete
- **Unsafe state**: deadlock possible (not certain)
- Requires: max resource needs declared in advance

**Banker's Algorithm** (multi-instance resources):
- Data: `Available[m]`, `Max[n,m]`, `Allocation[n,m]`, `Need[n,m]`
- `Need[i] = Max[i] − Allocation[i]`
- **Safety algorithm**: find process whose Need ≤ Available; add its Allocation to Available; repeat
- **Resource-request algorithm**: on request, tentatively allocate; run safety algorithm; grant if safe

**Detection and Recovery**:
- Single-instance: detect cycle in wait-for graph; O(n²) periodically
- Multi-instance: detection algorithm (similar to Banker's)
- Recovery: terminate processes (one at a time, or all); preempt resources (rollback, starvation risk)

---

## Ch8 — Main Memory

### Address Binding
| Stage | Binding | Notes |
|-------|---------|-------|
| Compile time | absolute addresses | must know memory location |
| Load time | relocatable addresses | linker resolves at load |
| Execution time | dynamic relocation | hardware support required |

### Base and Limit Registers
- Process confined to [base, base+limit)
- Hardware check on every memory access

### Paging
- Physical memory: **frames** of size 2^n bytes  
- Logical memory: **pages** of same size
- **Page table**: maps page number → frame number
- Physical address = frame\_number × page\_size + offset
- **Internal fragmentation**: last page may not be fully used
- No external fragmentation

**Translation-Lookaside Buffer (TLB)**:
- Associative cache for page table entries
- TLB hit: frame retrieved in 1 access; TLB miss: page table consulted
- **Effective Access Time (EAT)** = α(t_TLB + t_mem) + (1−α)(t_TLB + 2·t_mem)
  - α = TLB hit ratio, t_TLB = TLB lookup time, t_mem = memory access time
- **ASID (Address Space ID)** in TLB entries: avoids flush on context switch

**Shared Pages**: multiple processes map same frame; frame pointed to by multiple PTEs; must be read-only for code

### Page Table Structures

**Hierarchical paging** (multi-level):
- 32-bit address with 4KB pages: 2-level (10-bit outer, 10-bit inner, 12-bit offset)
- Reduces space: only populate page table levels that are in use

**Hashed page table**:
- Hash on page number; chain handles collisions
- Good for sparse address spaces; used in 64-bit systems

**Inverted page table**:
- One entry per physical frame; indexed by frame number
- Entry: (PID, page number)
- Reduces table size; increases lookup time (linear search or hash)

### Segmentation
- Logical address = (segment number, offset)
- **Segment table**: base + limit per segment
- User view: code segment, data segment, stack segment, etc.
- External fragmentation possible; no internal fragmentation

### Intel Pentium (Segmentation + Paging)
- Logical → linear (via segmentation) → physical (via paging)
- 2-level page table; 4KB or 4MB pages
- LDT (Local Descriptor Table) per process; GDT (Global) shared

---

## Ch9 — Virtual Memory

### Demand Paging
- Load page into memory only when needed (on first access)
- **Lazy swapper**: never swaps page into memory unless needed
- **Valid/invalid bit** in page table: invalid → page on disk or not in use

**Page Fault Handling**:
1. Check internal table: valid reference → invalid page
2. Find free frame (or replace)
3. Read page from disk into frame
4. Update page table; set valid bit
5. Restart faulting instruction

**Pure demand paging**: start with no pages loaded; fault on every page initially  
**Prepaging**: bring in multiple pages to reduce future faults (tradeoff: wasted if not used)

### Copy-on-Write (COW)
- On `fork()`, parent and child share same frames; marked read-only
- First write by either process → OS copies the page and makes it writable
- Avoids copying entire address space on fork

### Page Replacement Algorithms

**FIFO**: replace oldest page in memory  
- **Belady's anomaly**: more frames can cause more faults

**Optimal (OPT)**: replace page that will not be used for longest time in future  
- Optimal (provably), but requires future knowledge; used only as benchmark

**LRU (Least Recently Used)**: replace page not used for longest time in past  
- Approximates OPT; no Belady's anomaly
- Implementation: counters (timestamp on access), or stack (move to top on access)

**LRU Approximations**:
- **Reference bit**: hardware sets bit on access; periodically shifted into history byte
- **Clock algorithm (second chance)**: circular buffer; on replace, if ref bit = 1, clear and advance; if 0, replace
- **Enhanced clock**: use (reference, modify) pair; prefer (0,0) → (0,1) → (1,0) → (1,1)

**Counting algorithms**:
- **LFU**: replace least frequently used; counters decay over time
- **MFU**: replace most frequently used

### Frame Allocation
- **Fixed allocation**: equal or proportional to process size
- **Priority allocation**: more frames to higher priority processes
- **Global replacement**: any process can take frame from another
- **Local replacement**: process only replaces own frames (more predictable)

### Thrashing
- Process lacks enough frames; spends more time paging than executing
- **Cause**: global replacement, CPU scheduler sees low utilization, increases multiprogramming degree, worsens thrashing
- **Detection**: high page fault rate + low CPU utilization
- **Prevention**: local replacement, working-set model, page-fault frequency

**Working Set Model**:
- **Δ**: working set window (number of recent page references)
- Working set WSi(t, Δ) = set of pages referenced in last Δ references
- Total demand D = Σ|WSi|; if D > available frames → thrashing; suspend a process

**Page-Fault Frequency (PFF) control**:
- Set upper and lower PFF bounds
- Above upper bound → add frame; below lower bound → remove frame

### Memory-Mapped Files
- File I/O via memory access; page fault on first access loads file pages
- Multiple processes can map same file; share pages

### Slab Allocator
- **Cache**: per object-type collection of slabs
- **Slab**: one or more contiguous pages; divided into pre-initialized objects
- States: full (all allocated), partial (some free), empty (all free)
- Benefits: no fragmentation for fixed-size objects; fast allocation (no initialization)

**Buddy System**:
- Allocates in powers of 2; on free, coalesces with buddy (adjacent same-size block)
- Internal fragmentation up to 50%; fast coalescing

---

## Ch10 — File-System Interface

### File Attributes
Name, identifier, type, location, size, protection, timestamps (created, modified, accessed), owner

### File Operations
- `create`, `write`, `read`, `reposition` (seek), `delete`, `truncate`
- **Open-file table**: system-wide + per-process; tracks position, access mode, reference count
- `open()` returns file descriptor (UNIX) / handle (Windows)

### Access Methods
| Method | Use Case |
|--------|---------|
| Sequential | tape, simple reads |
| Direct (random) | databases, indexed files |
| Indexed sequential | large sequential files needing random access |

### Directory Structures
| Structure | Properties |
|-----------|------------|
| Single-level | simple; naming conflicts |
| Two-level | separate directory per user; no sharing |
| Tree-structured | arbitrary depth; absolute/relative paths |
| Acyclic-graph | shared files/directories; dangling pointers on delete |
| General graph | cycles; garbage collection needed for traversal |

**Hard link**: two directory entries point to same inode; reference counted  
**Symbolic link**: directory entry contains path to target; target can be on different FS

### File Sharing
- **Owner**: creates file; defines access
- **Group**: set of users sharing file; group ID in file
- **World/other**: all other users

### Mounting
- Mount point: empty directory in existing file system
- `mount(device, mount_point, fs_type)` attaches new file system
- Unmount must flush all data

### ACLs and Capability Lists
- **ACL (Access Control List)**: per-object list of (user/group, permissions)
- **Capability list**: per-subject list of (object, permissions)
- UNIX mode bits: simplified ACL (owner, group, world × read/write/execute)
- POSIX ACLs: extend UNIX with arbitrary user/group entries

### Consistency Semantics
| Semantic | Behavior |
|----------|---------|
| UNIX | immediate sharing; all writes visible immediately |
| Session | writes visible only after close (AFS-style) |
| Immutable-shared | file cannot be modified once shared |

---

## Ch11 — File-System Implementation

### Layered Design
```
Application programs
       ↓
Logical file system (metadata, FCBs, protection)
       ↓
File-organization module (logical→physical blocks)
       ↓
Basic file system (generic block R/W to device)
       ↓
I/O control (device drivers, interrupts)
       ↓
Devices
```

### File Control Block (FCB) / Inode
- File permissions, dates, owner, size, block pointers
- UNIX inode: 12 direct + 1 single indirect + 1 double indirect + 1 triple indirect block pointers

### Virtual File System (VFS)
- Object-oriented layer; provides uniform interface regardless of FS type
- **vnode**: abstract file node; contains pointer to actual inode + function table
- **Operations**: `lookup`, `create`, `link`, `unlink`, `open`, `close`, `read`, `write`, `stat`
- Allows simultaneous use of multiple FS types (ext2, NTFS, NFS)

### Allocation Methods

**Contiguous allocation**:
- File occupies contiguous blocks; entry = (start, length)
- Fast sequential/random access; external fragmentation; file size must be known
- **Extent-based**: contiguous chunks linked together

**Linked allocation**:
- Each block contains pointer to next; entry = (first block)
- No fragmentation; sequential access only; pointer overhead; reliability (one bad pointer loses rest)
- **FAT (File Allocation Table)**: pointer table in separate area; random access possible

**Indexed allocation**:
- Index block contains all block pointers for file
- Random access; no external fragmentation; index block overhead
- **Linked index blocks**: chain index blocks for large files
- **Multilevel index**: two-level index (UNIX inode style)
- **Combined scheme**: first n direct, then single/double/triple indirect (UNIX)

### Free-Space Management
| Method | Mechanism |
|--------|-----------|
| Bit vector (bitmap) | 1 bit per block; fast to find free blocks; must be in memory |
| Linked list | link all free blocks; traversal to find n free blocks |
| Grouping | first free block stores n−1 addresses of free blocks + next group |
| Counting | store (first free block, count) pairs |

### Journaling (Log-Structured)
- Write changes to circular log before applying to file system
- **Redo logging**: replay committed transactions after crash
- **Undo logging**: undo incomplete transactions after crash
- Guarantees metadata consistency; not necessarily data consistency
- **ext3**: journal metadata only or data+metadata; sequential writes improve performance

### NFS (Network File System)
- Sun's RPC-based distributed file system protocol
- **Stateless** (NFSv2/v3): server keeps no per-client state; idempotent operations; simple recovery
- **Stateful** (NFSv4): sessions, delegations, compound operations; better performance; harder recovery
- NFSv4: unified protocol (mount+NFS+locking), TCP-based, per-user security

### WAFL (Write Anywhere File Layout)
- NetApp's file system; RAID optimized; no fixed block locations for metadata
- **Snapshots**: copy-on-write; instant, space-efficient point-in-time copies

---

## Ch12 — Mass Storage

### Disk Scheduling Algorithms
| Algorithm | Mechanism | Characteristics |
|-----------|-----------|----------------|
| FCFS | service in arrival order | fair; poor seek performance |
| SSTF (Shortest Seek Time First) | service nearest request | starvation of distant requests |
| SCAN (elevator) | arm moves back and forth; service requests on the way | no starvation; higher variance |
| C-SCAN | one direction only; jump to other end | uniform wait time |
| LOOK | like SCAN but only to last request | more efficient than SCAN |
| C-LOOK | like C-SCAN but only to last request | most common in practice |

**Modern SSDs**: no seek time; FCFS adequate; wear leveling more important than seek optimization

### RAID Levels
| Level | Description | Overhead | Fault Tolerance |
|-------|-------------|---------|----------------|
| 0 | striping only | 0 | none |
| 1 | mirroring | 100% extra disk | 1 disk failure |
| 2 | bit-interleaved + Hamming | multiple parity | 1 bit error |
| 3 | byte-interleaved + single parity disk | 1 disk | 1 disk failure |
| 4 | block-interleaved + dedicated parity | 1 disk | 1 disk failure; parity disk bottleneck |
| 5 | block-interleaved + distributed parity | 1 disk | 1 disk failure; no bottleneck |
| 6 | P+Q redundancy (two parity blocks) | 2 disks | 2 disk failures |

**RAID 10 (1+0)**: mirror then stripe; better performance than RAID 5; more expensive

### Swap Space
- **Swap partition**: raw partition, no file system overhead; faster than swap file
- **Swap file**: file in normal FS; flexible size; slightly slower
- Linux: swap partition or swap file; multiple can be active simultaneously

### ZFS
- 128-bit address space; pools of storage (zpools); datasets within pools
- Built-in RAID-Z (software RAID); snapshots and clones; checksums on all data/metadata
- Copy-on-write: no in-place update; always writes new data then updates pointers
- Self-healing: detects and repairs silent data corruption

### Stable Storage
- Survives any single failure
- Implementation: two copies of every block; write both; on failure, restore from good copy
- **Write-ahead logging** prevents partial writes

---

## Ch13 — I/O Systems

### I/O Hardware Interaction
| Method | Mechanism | CPU Involvement |
|--------|-----------|----------------|
| Polling | CPU repeatedly reads status register | 100% during I/O |
| Interrupt-driven | device interrupts CPU when done | only at completion |
| DMA | controller transfers directly to memory | only at start and end |

**Interrupt priority levels**: higher priority interrupts preempt lower; NMI cannot be masked

### Application I/O Interface
- **Block devices**: sectors, seek, read/write blocks; HDD, SSD, tape
- **Character devices**: stream of bytes; keyboard, mouse, serial ports
- **Network sockets**: send/receive, select/poll for I/O readiness
- **Clocks and timers**: current time, elapsed time, timer to trigger operation

### Kernel I/O Subsystem

**Buffering**:
- **Single buffer**: producer writes while consumer processes previous buffer
- **Double buffer**: two buffers; producer fills one while consumer empties other
- **Circular buffer**: ring of buffers for sustained throughput
- Purposes: handle speed mismatch; handle size mismatch (blocking); copy semantics

**Caching**: copies of data for faster access; distinct from buffer (buffer may be only copy)

**Spooling**: intermediate store for devices that cannot interleave output (printer); per-job output area

**Device reservation**: exclusive access; deadlock possible; OS must handle carefully

### I/O Scheduling
- Maintain per-device queue; reorder requests to optimize (e.g., SCAN for disks)
- Priority scheduling: urgent requests moved to front

### STREAMS (UNIX)
- Full-duplex communication channel between user process and device driver
- **Stream head** → queue → **modules** (push/pop) → queue → **driver end**
- Each module has read queue and write queue
- Messages flow: `write()` → stream head → modules → driver; `read()` → reverse
- Non-blocking; flow control between adjacent modules

---

## Ch14 — Protection

### Domains
- **Protection domain**: set of (object, rights) pairs
- Process executes in a domain; can switch domains (domain transition)
- UNIX: domain = user (UID); setuid bit changes domain temporarily

### Access Matrix
- Rows = domains; Columns = objects; Entries = access rights
- Too large to store directly → store by row (capability list) or by column (ACL)

| | File1 | File2 | Printer |
|--|-------|-------|---------|
| D1 | read | read,write | |
| D2 | | | print |
| D3 | read | | print |

**Implementation**:
- **ACL (by column)**: for each object, list of (domain, rights); stored with object; efficient revocation
- **Capability list (by row)**: for each domain, list of (object, rights); unforgeable tokens; hard to revoke

### MULTICS Protection Rings
- Rings 0–7 (0 = most privileged)
- Process segment has access bracket [low, high]
- Call into lower-numbered ring allowed only through defined **gates**
- Provides fine-grained privilege separation

### RBAC (Role-Based Access Control)
- Users → roles → permissions
- Principle of least privilege: assign minimum necessary permissions
- Role activation/deactivation; role hierarchy; separation of duty

### Hydra and CAP Systems
- **Hydra**: capability-based; generic rights (read, write, execute) + template for type-specific rights; procedure capabilities
- **CAP**: two types of capabilities — data capabilities (unforgeable, hardware-protected) and software capabilities (interpreted by tagged software)

### Java Protection Domains
- **Sandbox**: applets confined; no native methods; limited API access
- **Security manager**: `checkPermission()` called before sensitive operations
- **Code source + Policy**: permissions granted based on code origin (URL) and signing certificate

---

## Ch15 — Security

### Violation Categories
| Category | Definition |
|----------|-----------|
| Confidentiality breach | unauthorized reading of data |
| Integrity breach | unauthorized modification of data |
| Availability breach | denial of legitimate access |
| Service theft | unauthorized use of resources |
| Denial of service (DoS) | prevent legitimate use |

### Attack Types
- **Masquerading**: attacker poses as authorized user
- **Replay attack**: capture and retransmit valid message
- **Man-in-the-middle**: attacker intercepts communication between two parties
- **Session hijacking**: take over authenticated session

### Security Layers
1. Physical (protect hardware)
2. Human (social engineering, phishing)
3. OS (code quality, configuration)
4. Network (firewalls, encryption)

### Program Threats

**Trojan horse**: program with hidden malicious function; exploits program's privileges

**Trap door (back door)**: secret code entry point left by developer; bypasses authentication

**Logic bomb**: code triggered by specific condition (date, event); insider threat

**Buffer overflow (stack smashing)**:
1. Attacker inputs data larger than target buffer
2. Overwrites adjacent stack memory including saved return address
3. Return address redirected to injected shellcode
4. On function return, shellcode executes with process privileges
- **Defenses**: ASLR (address space layout randomization), stack canaries, non-executable stack (NX/DEP), bounds-checking compilers

### Virus Taxonomy
| Type | Mechanism |
|------|-----------|
| File (parasitic) | appends to executable; activates on execution |
| Boot | infects MBR or boot sector; loads before OS |
| Macro | embedded in documents; activates in application |
| Source code | modifies source before compilation |
| Polymorphic | mutates code each infection; same behavior |
| Encrypted | body encrypted; only decryptor constant |
| Stealth | hides modifications (patch OS calls to lie) |
| Tunneling | installs below AV software at interrupt level |
| Multipartite | infects multiple target types |
| Armored | obfuscated to resist disassembly |

### Worms
- Self-replicating across networks; no host program needed
- **Morris worm (1988)**: exploited `finger` buffer overflow, `sendmail` debug mode, `rsh`/`.rhosts` trust; caused first internet-wide crisis

### Network Attacks
- **Port scanning**: enumerate open ports and services (nmap, Nessus); reconnaissance tool
- **DoS**: flood target; exhaust resources; TCP SYN flood (half-open connections) exhausts connection table
- **DDoS**: distributed sources; botnet-driven; harder to filter

### Cryptography

**Symmetric key encryption**:
- Same key for encrypt and decrypt
- DES: 56-bit key, 64-bit blocks; broken by brute force
- 3DES: 3 rounds of DES; 112-bit effective
- AES: 128/192/256-bit keys; current standard

**Asymmetric (public-key) encryption (RSA)**:
1. Choose large primes p, q; N = p×q
2. Choose e coprime to (p−1)(q−1); compute d such that e·d ≡ 1 mod (p−1)(q−1)
3. Public key: (e, N); private key: (d, N)
4. Encrypt: C = M^e mod N; Decrypt: M = C^d mod N
- Security: factoring N is computationally hard

**Stream cipher (RC4)**: generates keystream XORed with plaintext; fast

**Hash functions**:
- One-way; fixed-size digest; collision-resistant
- MD5: 128-bit (broken — collisions found)
- SHA-1: 160-bit (weakened)
- SHA-256/SHA-3: current standards

**MAC (Message Authentication Code)**: HMAC(key, message) → integrity + authentication without non-repudiation

**Digital signatures**: sender signs hash with private key; receiver verifies with public key; provides integrity + non-repudiation

### Key Distribution
- **Certificate Authority (CA)**: trusted third party; issues X.509 certificates (name, public key, CA signature)
- **Certificate chain**: root CA → intermediate CA → end-entity cert
- **Web of trust (PGP)**: users sign each other's public keys; no central authority

### SSL/TLS Protocol
1. Client hello → Server hello (nc → ns, cipher suite, certificate)
2. Client verifies server certificate; generates **pre-master secret (pms)**; encrypts with server public key
3. Both derive **master secret (ms)** from pms + nc + ns
4. **Session keys** derived from ms: 4 keys (client encryption, server encryption, client MAC, server MAC)
5. All subsequent traffic encrypted and MAC'd

### User Authentication
- **Passwords**: stored as `salt + one-way-hash(salt + password)`; salt prevents rainbow tables
- **One-time passwords**: S/Key (hash chain); hardware tokens (TOTP)
- **Two-factor authentication**: password + physical token or biometric
- **Biometrics**: false accept rate vs. false reject rate; crossover error rate (CER)

### Security Defenses

**Intrusion Detection/Prevention (IDS/IDP)**:
- **Signature-based**: match known attack patterns; low false positives; misses new attacks
- **Anomaly-based**: detect deviations from baseline; catches new attacks; higher false positives
- **Tripwire**: file-integrity monitor; detects unauthorized modifications

**Antivirus**: signature scanning + heuristics + sandboxing; arms race with polymorphic/encrypted viruses

**Auditing/Logging**: record all security-relevant events; detect after-the-fact; protect log integrity

**Firewalls**:
- **Network firewall (DMZ)**: filters by IP, port, protocol; stateful packet inspection
- **Personal firewall**: per-host software; controls per-application
- **Application proxy**: intermediary; full protocol understanding; breaks end-to-end connectivity
- **System-call firewall**: monitors/restricts kernel calls by application

### DoD Security Classification (Orange Book)
| Class | Name | Features |
|-------|------|---------|
| D | Minimal | no protection |
| C1 | Cooperative | basic user/data separation |
| C2 | Controlled access | individual-level ACLs, audit |
| B1 | Labeled | sensitivity labels, mandatory access control |
| B2 | Structured | covert channels addressed, trusted path |
| B3 | Security domains | full ACLs, audit, minimal TCB |
| A1 | Verified design | formal mathematical verification |

---

## Ch16 — Distributed System Structures

### Motivations
- **Resource sharing**: files, printers, databases across sites
- **Computation speedup**: partition tasks; load sharing
- **Reliability**: if one site fails, others continue
- **Communication**: email, messaging between users

### Network OS vs. Distributed OS
| | Network OS | Distributed OS |
|-|-----------|---------------|
| User awareness | user knows of multiple machines | transparent; single system image |
| Login | telnet/SSH to remote machine | automatic process migration |
| File access | explicit remote access (FTP) | data migration transparent |
| Example | traditional UNIX + NFS | true DOs (research prototypes) |

### Network Types
| Type | Speed | Error Rate | Distance |
|------|-------|-----------|---------|
| LAN | 10–1000 Mbps | low | building/campus |
| WAN | 1 Kbps–100 Mbps | higher | city/country/world |
| MAN | between LAN and WAN | medium | city |

### Topologies
- **Fully connected**: every node connected to every other; expensive, most reliable
- **Tree**: hierarchical; single points of failure at internal nodes
- **Ring**: each node connected to two neighbors; 2 links prevent partition from single failure
- **Star**: all connect through center; center failure disconnects all; simple management

### Routing
| Type | Mechanism |
|------|-----------|
| Fixed | static routing table; no adaptation |
| Virtual circuit | path established at connection setup; packets follow path |
| Dynamic | routing table updated based on topology; adapts to failures |

### Packet Switching Strategies
| Strategy | Description |
|----------|-------------|
| Circuit switching | dedicated channel; fixed bandwidth; good for voice |
| Message switching | store-and-forward whole messages; high latency |
| Packet switching | messages broken into fixed-size packets; most common; efficient bandwidth use |

### Media Access Control
- **CSMA/CD (Ethernet)**: listen before transmit; detect collision and retransmit; exponential backoff
- **Token passing (Token Ring/FDDI)**: token circulates; only token holder transmits; no collision; predictable latency

### ISO OSI 7-Layer Model
| Layer | Function | Examples |
|-------|---------|---------|
| 7. Application | user interface to network | HTTP, FTP, DNS |
| 6. Presentation | format, encryption | SSL, TLS |
| 5. Session | session management | RPC, NetBIOS |
| 4. Transport | end-to-end reliability | TCP, UDP |
| 3. Network | routing, addressing | IP |
| 2. Data link | framing, error detection | Ethernet, Wi-Fi |
| 1. Physical | bits on wire | coax, fiber, radio |

### TCP/IP vs. ISO
- TCP/IP: 4 layers (Application = 5-7, Transport, Internet, Network access = 1-2)
- **IPSec**: network-layer encryption and authentication; used for VPNs
- **SSL/TLS**: between transport and application; protects HTTP, SMTP, etc.

### Fault Tolerance
- **Failure detection**: periodic heartbeats/handshaking; timeout → suspect failure
- **Reconfiguration**: update routing tables, redistribute load after detected failure
- **Clustering**: multiple machines act as one; failover when node fails

### Scalability
- Avoid centralized resources (bottlenecks and single points of failure)
- Avoid centralized control (routing, naming)
- Avoid centralized algorithms requiring global knowledge
- Use lightweight communication (user-level threads, async I/O)

---

## Ch17 — Distributed File Systems

### Naming and Transparency
| Property | Definition |
|----------|-----------|
| Location transparency | file name does not reveal physical location (static) |
| Location independence | name unchanged when file moves (dynamic) |

**Naming approaches**:
- **host:localname** (Ibis): explicit host; no transparency
- **NFS automount**: mount points; transparent within namespace
- **Global namespace** (AFS, Coda): all files in single namespace regardless of server

### Remote Service vs. Caching
- **Remote service**: all operations on server; simple consistency; network-latency on every access
- **Client-side caching**: copies locally; reduces network traffic; consistency problem

**Cache locations**:
- **Disk cache**: survives client crash; limited by disk I/O speed
- **Main memory cache**: fastest access; lost on crash; can serve remote machines

### Cache Update Policies
| Policy | Behavior |
|--------|---------|
| Write-through | write to cache and server simultaneously; consistent; high traffic |
| Delayed-write (write-back) | write to cache; flush to server periodically; risk of data loss |
| Write-on-close | flush to server when file closed (AFS default) |

**Sprite**: delayed-write with 30-second flush interval; disable caching if file shared by multiple writers

### Cache Consistency
- **Client-initiated**: client checks with server periodically; **fixed interval** (NFS: 3 sec for files, 30 sec for dirs) or **on-open**
- **Server-initiated (callback)**: server tracks cached copies; sends invalidation message on update; AFS uses callbacks; better consistency; stateful

### Stateful vs. Stateless Servers
| | Stateful | Stateless |
|-|---------|-----------|
| Example | AFS, NFSv4 | NFSv2/v3 |
| Operations | session-based; leases | idempotent |
| Performance | higher (fewer round trips) | lower |
| Crash recovery | complex; must re-establish state | simple; just retry |
| Open files | server tracks | client re-opens |

### NFS v4
- Unified protocol: mount + NFS + locking in single protocol
- TCP-based (not UDP)
- **Delegation**: server grants client right to manage caching without checking back
- Compound operations: batch multiple operations in one RPC
- Per-user security (Kerberos)

### AFS (Andrew File System)
- **Vice**: server processes; **Virtue**: client daemons (Venus)
- **fid**: 96-bit file identifier = volume ID (32-bit) + vnode number (32-bit) + uniquifier (32-bit)
- **Callback mechanism**: server promises to call client if file changes; client uses cached copy confidently until callback
- **Session semantics**: client sees consistent view within session; writes visible to others after close
- **64KB file caching**: entire file or 64KB chunk fetched on open
- **Volumes**: administrative units for quotas, replication, migration; volume-location database maps volume → server

---

## Ch18 — Distributed Coordination

### Happened-Before Relation (→)
1. If A and B are in same process and A before B, then A → B
2. If A = send of message and B = receive of same message, then A → B
3. Transitivity: if A → B and B → C then A → C
4. Concurrent events: neither A → B nor B → A

### Logical Clocks (Lamport Timestamps)
- Each process maintains counter LC
- On event: LC++
- On send: include current LC in message
- On receive: LC = max(LC_local, LC_message) + 1
- If A → B then LC(A) < LC(B); converse not guaranteed

### Distributed Mutual Exclusion

**Centralized coordinator**:
- Coordinator grants access; maintains queue
- 3 messages per entry: request, grant, release
- Single point of failure

**Ricart-Agrawala (fully distributed)**:
- Process wanting to enter: timestamp request, broadcast to all n−1 processes
- Recipient: if not wanting entry or has lower timestamp → reply OK; else defer
- Process enters when has n−1 OKs
- Messages: 2(n−1) per entry
- Timestamp ordering resolves ties (lower PID wins)

**Token-ring algorithm**:
- Logical ring; token circulates; holder may enter CS; then pass token
- 1 to ∞ messages per entry depending on ring traffic

### Two-Phase Commit (2PC) for Atomicity
**Phase 1 (Prepare)**:
1. Coordinator sends `prepare` to all participants
2. Each participant writes to stable storage; replies `ready` or `abort`

**Phase 2 (Commit/Abort)**:
1. If all replied `ready`: coordinator writes `commit` to log; sends `commit` to all
2. If any replied `abort`: coordinator writes `abort` to log; sends `abort` to all

**Problem**: if coordinator fails after Phase 1 but before Phase 2, participants block indefinitely  
**Solution**: 3PC (three-phase commit) or Paxos consensus

### Distributed Concurrency Control

**Locking approaches**:
| Method | Mechanism |
|--------|-----------|
| Local lock managers | each site locks its own data; simple but no global deadlock detection |
| Single-coordinator | one site grants all locks; bottleneck |
| Majority protocol | lock at >n/2 sites; tolerates minority failures |
| Biased | 1 site for shared, all sites for exclusive |
| Primary copy | one designated primary handles all locks for data item |

**Timestamping**:
- Centralized: one server issues timestamps
- Distributed: concatenate local clock + site ID; unique without coordination

### Deadlock in Distributed Systems

**Prevention**:
- **Wait-die**: older process waits; younger process is killed ("dies") when it would have to wait; older processes never die
- **Wound-wait**: older process "wounds" (kills) younger; younger waits for older; older processes never wait

**Detection**:
- **Centralized**: one site maintains global wait-for graph; requires periodic updates from all sites
- **Fully distributed**: each site maintains local wait-for graph; propagate potential cycles via Pex (phantom) nodes; detect when Pex node returns to originating site

### Election Algorithms

**Bully algorithm**:
1. Process P notices coordinator failure; sends Election to all higher-ID processes
2. If no response → P becomes coordinator; broadcasts Coordinator message
3. If response → higher process takes over election
4. Highest active process always wins

**Ring algorithm**:
1. Process P sends Election(P) to neighbor
2. Each process forwards Election(max(self, received)) 
3. When message returns to P with P's ID → P becomes coordinator; broadcasts Coordinator
4. Lower overhead than Bully for large systems

### Byzantine Generals Problem
- **Problem**: n processes must agree despite m traitors that send contradictory messages
- **Condition**: n ≥ 3m + 1 (cannot tolerate more than 1/3 faulty processes)
- **Algorithm**: two rounds of exchange; processes share received values; majority vote

---

## Ch19 — Real-Time Systems

### Real-Time Classifications
| Type | Guarantee | Examples |
|------|---------|---------|
| Hard real-time | missing deadline = system failure | airbags, pacemakers, flight control |
| Soft real-time | deadline miss degrades service; higher priority | multimedia, online transactions |

### Characteristics
- Single-purpose or small set of purposes
- Small memory footprint (embedded)
- Inexpensive hardware targets
- Strict timing requirements

### Address Translation Options (fastest to slowest)
1. **Real-addressing mode**: P = L (logical = physical); fastest; no translation
2. **Relocation register**: P = L + R; one addition; no page-table lookup
3. **Full virtual memory with TLB**: standard paging; slowest; highest flexibility

### Preemptive Kernel Approaches
- **Preemption points**: kernel inserts safe preemption points; bounded latency between points
- **Lock-based**: preemption disabled only in critical sections; shorter non-preemptible periods

### Latency Metrics
- **Interrupt latency**: time from interrupt arrival to start of ISR
- **Dispatch latency**: time to switch from interrupted process to next process (includes conflicts phase: preempt kernel, release locks)

### Priority Inversion and Inheritance
- **Priority inversion**: high-priority H blocked by low-priority L holding resource R; medium M runs (preempts L)
- **Priority-inheritance protocol**: L temporarily inherits H's priority while holding H's resource; M cannot preempt L

### Scheduling Algorithms

**Rate-Monotonic (RM) Scheduling**:
- Static priority assignment: priority = 1/period (shorter period = higher priority)
- **Optimal** among all fixed-priority algorithms
- Worst-case CPU utilization bound: U = N × (2^(1/N) − 1)
  - N=1: 100%, N=2: 83%, N→∞: ln(2) ≈ 69%
- If total utilization ≤ 69%, always schedulable; above bound, may miss deadlines

**Earliest Deadline First (EDF)**:
- Dynamic priority: priority = 1/deadline (earlier deadline = higher priority)
- **Theoretically optimal**: can achieve 100% CPU utilization for feasible sets
- Works for periodic and aperiodic tasks
- More complex scheduling logic than RM

**Proportional Share**:
- T total shares; application gets N shares → N/T of CPU
- **Admission control**: reject requests if insufficient shares available

### POSIX Real-Time
- `SCHED_FIFO`: real-time FCFS; no time slicing
- `SCHED_RR`: real-time round-robin

### VxWorks Real-Time OS
- **Wind microkernel**: minimal kernel
- **256 priority levels** (0 = highest)
- **Preemptive priority scheduling** + round-robin within same priority
- Bounded interrupt latency and dispatch latency
- Priority inheritance built in
- IPC: pipes, semaphores, mutexes, message queues
- **Two-level virtual memory**: cache control (physical memory management) + VxVMI (virtual memory interface for optional VM)

---

## Ch20 — Multimedia Systems

### Continuous Media Characteristics
- Frames at fixed rate (24–30 fps for video; 8–44.1 KHz for audio)
- **Temporal requirements**: frames must be delivered on schedule or quality degrades
- Compression essential: uncompressed video = hundreds of Mbps

### Delivery Modes
| Mode | Description |
|------|-------------|
| Local playback | media on local disk |
| Progressive download | stored on client during playback |
| Real-time streaming (stored) | server streams; client buffers |
| Live streaming | real-time capture and distribution |

### MPEG Standards
| Standard | Resolution | Bitrate | Application |
|----------|-----------|---------|-------------|
| MPEG-1 | 352×240 | 1.5 Mbps | VCR quality; MP3 audio |
| MPEG-2 | 720×480–1920×1080 | 1.5–15 Mbps | DVD, HDTV |
| MPEG-4 | scalable | variable | handheld, 2D/3D animation, internet |

**MPEG compression**: I-frames (full); P-frames (predicted from previous); B-frames (bidirectional interpolated)  
**Lossy compression**: perceptual coding; removes information not perceivable  
**Lossless**: all information preserved; lower compression ratios

### QoS for Multimedia
| Parameter | Definition |
|-----------|-----------|
| Throughput | minimum data rate required |
| Delay | maximum latency |
| Jitter | variation in delay; critical for smooth playback |
| Reliability | packet loss tolerance |

**QoS levels**:
- **Best-effort**: no guarantees (standard internet)
- **Soft QoS**: statistical guarantees; priority
- **Hard QoS**: strict reservations (RSVP, ATM)

**Admission control**: accept new stream only if resources exist without harming current streams

### CPU Scheduling for Multimedia
- Hard real-time streams → EDF or rate-monotonic
- Soft real-time → priority scheduling with multimedia class
- Must account for decoding overhead per frame

### Disk Scheduling for Continuous Media
- **EDF disk scheduling**: service requests ordered by deadline
- **SCAN-EDF**: batch requests with same deadline; serve in SCAN order within batch
- **Striping**: spread video across multiple disks; parallel read increases throughput

### Multicasting
- **Unicast**: one sender → one receiver; scales poorly for many viewers
- **Broadcast**: one sender → all hosts; inefficient
- **Multicast**: one sender → subscribed group; group managed by IGMP; routers replicate

### RTSP (Real Time Streaming Protocol)
- Stateful; client can SETUP, PLAY, PAUSE, TEARDOWN
- Uses RTCP for control; RTP for data
- vs. HTTP: HTTP stateless; RTSP has session concept; RTSP supports play/pause

### CineBlitz Admission Control
- C-SCAN disk scheduling in cycles of duration T
- Accept new stream i if:
  1. Buffer space ≥ 2 × T × r_i (double buffering)
  2. Total retrieval time ≤ T: `2×t_seek + Σ(blocks_k × t_rot) + Σ(T × r_k / r_disk) ≤ T`
  where t_seek = seek time, t_rot = rotation time, r_k = stream k rate, r_disk = disk data rate

---

## Ch21 — Linux System

### History
| Version | Year | Key Feature |
|---------|------|-------------|
| 0.01 | 1991 | Torvalds; ran on 80386 |
| 1.0 | 1994 | TCP/IP networking; ext2fs |
| 2.0 | 1996 | SMP; Alpha, SPARC port |
| 2.6 | 2003 | O(1) scheduler; preemptive kernel; better SMP |

- GPL license: source must remain open
- **Monolithic kernel** with **loadable modules**

### Components
- **Kernel**: runs in privileged mode; all kernel code
- **System libraries** (glibc): POSIX interface; translates system calls
- **System utilities**: tools, daemons; user-space programs

### Kernel Modules
- Load/unload without reboot: `insmod`, `rmmod`, `modprobe`
- **Module management**: symbol table lookup (resolve interdependencies); two-stage load (allocate, link symbols)
- **Driver registration**: character, block, network, file system, protocol, binary format
- **Conflict resolution**: I/O port ranges, IRQ lines, DMA channels reserved to prevent conflicts

### Process Model
- `fork()` creates copy; `exec()` replaces with new program
- `clone(flags)`: create thread-like task sharing resources; flags:
  - `CLONE_FS`: shared file system context
  - `CLONE_VM`: shared virtual memory
  - `CLONE_SIGHAND`: shared signal handlers
  - `CLONE_FILES`: shared file descriptor table
- **No distinction** between threads and processes internally; all are "tasks"

**Process identity**: PID, credentials (UID/GIDs), personality (execution domain)

**Process context**: scheduling context, accounting, file table, FS context, signal-handler table, VM context

### Scheduling (2.6 O(1) Algorithm)
- **Priority ranges**: real-time 0–99; nice-adjusted 100–140 (0=highest)
- **Two priority arrays per CPU**: active (currently runnable), expired (used up quantum)
- **Bitmap**: find highest-priority non-empty queue in O(1)
- **Dynamic priority**: adjusted based on interactivity; more sleep time → higher priority boost
- **Time quantum**: inversely proportional to priority; higher priority = longer quantum
- **Swap**: when active array empty, swap active/expired; O(1) operation
- **Soft real-time**: FCFS + RR within real-time range; never demoted to expired

### Kernel Synchronization
- **Spinlocks**: used on SMP; busy-wait; good for very short critical sections
- **Preempt enable/disable**: on single CPU, disable preemption instead of spinlock
- **preempt_count field**: incremented when in non-preemptible section; scheduler checks before switch
- **Top half** (interrupt handlers): run with interrupts disabled; very short
- **Bottom half** (deferred): run with interrupts enabled but non-preemptible; longer work
- **Semaphores**: for long-duration critical sections; process sleeps

**SMP evolution**: BKL (Big Kernel Lock, 2.2) → fine-grained spinlocks per subsystem (2.6) + processor affinity + load balancing

### Memory Management

**Memory Zones**:
| Zone | Range (x86) | Usage |
|------|-------------|-------|
| ZONE_DMA | 0–16 MB | ISA DMA devices |
| ZONE_NORMAL | 16–896 MB | standard kernel mappings |
| ZONE_HIGHMEM | >896 MB | requires special mapping |

**Page allocator**: buddy system per zone; allocates power-of-2 page counts; coalesces buddies on free

**kmalloc()**: splits pages from buddy allocator; allocation permanent until freed; no initialization

**Slab allocator**:
- **Cache**: per object type (e.g., `task_struct` cache, `inode` cache)
- **Slabs**: one or more contiguous pages within a cache
- **Objects**: pre-initialized instances within slabs
- **States**: full (all objects allocated), partial (some free), empty (all free)
- New allocation: take from partial slab; if none, take from empty; if none, allocate new slab
- **Benefit**: avoids repeated initialization; reduces fragmentation for fixed-size objects

**Virtual memory regions (vm_area_struct)**:
- Logical view: per-process; balanced binary tree of regions
- Each region: start, end, permissions, backing (anonymous/file)
- Page tables: physical view; created on demand by page fault

**Page fault handling**: 
- Anonymous (demand-zero): allocate frame, zero-fill
- File-backed: read from file into new frame
- Copy-on-write: copy shared frame on write

**Swapping**: modified clock / LFU with age; next-fit block allocation in swap area; page-table entry records swap location

### ELF Loading and Dynamic Linking
- ELF sections mapped to virtual memory regions
- Layout: text + data at low addresses; heap grows up (brk pointer); stack at top grows down
- **Dynamic linking**: shared library mapped into process address space
- **PIC (Position-Independent Code)**: GOT (Global Offset Table) for data; PLT (Procedure Linkage Table) for functions
- Static linker inserts stub; first call to function → PLT entry calls dynamic linker → resolves symbol → patches GOT

### VFS (Virtual File System)
**Four object types**:
| Object | Purpose |
|--------|---------|
| inode | individual file metadata |
| file | open file; per-process state |
| superblock | mounted file system |
| dentry | directory entry; path component cache |

Each object has a function table (operations); concrete FS implements functions  
**Dentry cache**: hash table + LRU; avoids repeated path traversal; critical for performance

### ext2 File System
- **Block groups**: like FFS cylinder groups; each has superblock copy, block bitmap, inode bitmap, inodes, data blocks
- **Bitmap allocation**: byte search (find non-zero byte), then bit search; contiguous search
- **Preallocation**: 8 contiguous blocks pre-allocated on write; reduces fragmentation
- **Block sizes**: 1/2/4 KB (configured at mkfs time)
- **Inode indirect blocks**: direct (12) + single indirect + double indirect + triple indirect

### ext3 Journaling
- **Journal**: circular log buffer containing metadata update records
- **Transaction**: group of related metadata changes; committed atomically
- **Replay on crash**: redo committed, ignore incomplete
- **Write ordering**: journal writes before data; sequential I/O pattern improves performance
- Modes: journal (data+metadata), ordered (metadata only, data before journal), writeback (metadata only, no ordering)

### /proc File System
- **Synthetic FS**: generates content on read; stores nothing on disk
- **Inode = PID (top 16 bits) + info type (low 16 bits)**
- Per-process: `/proc/PID/{maps, status, fd/, ...}`
- System-wide: `/proc/cpuinfo`, `/proc/meminfo`, `/proc/net/...`
- **Dynamic entries**: modules can register entries
- **sysctl()**: binary interface for kernel parameters; also `/proc/sys/`

### I/O
**Block devices (ext3, 2.6 deadline scheduler)**:
- **Sorted queue**: all requests in sector order (like SSTF/SCAN)
- **Read queue**: reads given deadline (default 500ms); pulled before sorted queue when deadline expires
- **Write queue**: writes given deadline (default 5s)
- Goal: prevent request starvation while maintaining locality

**Character devices**: line disciplines (tty, PPP, SLIP); stacked between driver and process

**Network devices**: indirect via socket interface; not accessed like files

### Networking
**Three layers**:
1. **Socket interface** (BSD sockets): `socket(), bind(), listen(), accept(), connect(), send(), recv()`
2. **Protocol drivers**: TCP, UDP, IP; protocol-specific processing
3. **Device drivers**: physical send/receive via NIC

**skbuff (socket buffer)**: kernel data structure for network packets; passed through layers without copying

**TCP/IP**:
- **IP routing**: FIB (Forwarding Information Base) + route cache; firewall chains (input/forward/output)
- **IP fragment reassembly**: buffer until all fragments arrive
- **TCP/UDP socket lookup**: 4-tuple hash (src IP, src port, dst IP, dst port) → socket

### Security
- **PAM (Pluggable Authentication Modules)**: configurable authentication stack; stack of modules per service
- **UID/GID access control**: kernel checks on every file/IPC operation
- **setuid**: real UID (actual user), effective UID (for access checks), saved UID (restore after drop)
- **fsuid/fsgid**: separate identity for file operations only (NFS servers need this)
- **File descriptor passing**: pass open FDs between processes via Unix domain sockets; capability transfer

---

## Ch22 — Windows XP

### History
- OS/2 (Microsoft+IBM, 1987) → NT (Dave Cutler from DEC VMS, 1988) → Windows NT 3.1 (1993) → NT 4.0 (GUI in kernel, 1996) → Windows 2000 (Active Directory, 2000) → Windows XP (Oct 2001; first 64-bit consumer Windows)

### Design Goals
- Security; reliability; Windows+POSIX+DOS compatibility; high performance; extensibility; portability; international support (Unicode native)

### Architecture Layers
```
User mode:    [Win32 subsystem] [POSIX] [DOS VDM] [Applications]
              ──────────────── LPC ────────────────────────────
Kernel mode:  [Executive: Object Manager, VM, Process, I/O, Cache, Security, PnP, Registry]
              [Kernel dispatcher: scheduling, sync, APC/DPC, exceptions]
              [HAL: hardware abstraction]
              [Hardware]
```

- **HAL**: DLL isolating hardware differences; device drivers use HAL APIs not raw hardware
- **LPC (Local Procedure Call)**: optimized message-passing between user-mode components
- **Unicode native**: ANSI emulation via NLS API

### 22.3.2 Kernel (Dispatcher)

**Thread states**: ready, standby (next to run), running, waiting, transition (waiting for resources), terminated

**Priority levels**: 32 levels; 0–15 variable (user threads), 16–31 real-time  
**Scheduling**: highest-priority ready thread runs; time quantum; preemption by higher priority

**Dynamic priority adjustment**:
- End of quantum for variable thread → priority lowered (never below base); limits CPU hog
- After I/O wait → priority boosted (keyboard=large, disk=moderate); improves interactive response
- Foreground window process → quantum multiplied by 3

**Interrupt Request Levels (IRQLs)**: 32 levels; hardware interrupts via HAL; kernel masks interrupts ≤ current IRQL

**Synchronization primitives**:
- **Event object**: notification (wake all) or synchronization (wake one)
- **Mutant**: kernel/user mutual exclusion with ownership
- **Mutex**: kernel-mode only; deadlock-free (waiter can detect deadlock)
- **Semaphore**: counter-based gate
- **Timer**: schedule periodic events

**APC (Asynchronous Procedure Call)**: break into thread; used for I/O completion, thread start, alerts  
**DPC (Deferred Procedure Call)**: lower priority than device interrupts; deferred ISR processing; timer expiry; quantum end

**Exception handling**: architecture-independent exceptions defined; user-mode: debugger port → exception handler → exception port → subsystem → terminate; kernel-mode: blue screen (bugcheck)

### 22.3.3 Executive Components

**Object Manager**:
- Abstract name space (not file-system-rooted; directories of named objects; symbolic links)
- All kernel entities managed as objects: handles, reference counts, ACL check on open
- `parse()`, `query_name()`, `security()` virtual methods on object types
- Object table per process; kernel handle table in system process
- Temporary vs. permanent objects; permanent have extra reference

**Virtual Memory Manager**:
- 4GB virtual per process (IA32): lower 2GB user; upper 2GB kernel (mostly shared)
- 3GB mode: 1GB kernel, 3GB user (large DB apps)
- Two-step allocation: `VirtualAlloc(MEM_RESERVE)` → `VirtualAlloc(MEM_COMMIT)`
- **Shared memory**: section objects; views; prototype PTEs for shared pages
- **Copy-on-write**: shared pages marked RO; on write, VM copies page privately
- Page states: valid, free, zeroed, modified, standby, bad, transition
- **Physical page lists**: modified (must write before reuse), standby (copy on disk, can reuse), free, zeroed
- Per-process FIFO replacement; default working set 50 pages; adjusted by VM manager
- Prefetching: fault in adjacent pages (locality); cluster writes

**IA32 page table**: 2-level; PDE (10 bits) → PTE (10 bits) → offset (12 bits); TLB; self-mapped in virtual space  
**PAE**: 3-level; 64-bit entries; 4 top-level entries; supports 64GB physical  
**IA64**: 3-level; 8TB user space (43-bit)

**Page File PTE format (when invalid)**: 5-bit protection + 20-bit page-file offset + 4-bit paging file number + 3-bit state

**Process Manager**:
- `CreateProcess()` → Win32 → executive process object → thread object
- No parent-child hierarchy in kernel; handled by subsystems
- **Job objects**: limit CPU/working set/affinity for groups of processes
- `clone()`-style cross-process operations (read/write virtual memory, inject threads)
- **Impersonation**: thread uses client's token; fundamental to client-server model
- APCs for I/O completion, alerts, thread start

**LPC (Local Procedure Call)**:
- Server publishes connection port; client sends connection request; channel created (pair of private ports)
- Three message techniques: (1) small → message queue copy; (2) large → shared section object; (3) direct process memory R/W
- Window manager uses dedicated event-pair + section for GUI messaging

**I/O Manager**:
- Fundamentally **asynchronous**; synchronous = explicit wait
- I/O request packets (IRPs) routed through driver stack
- **Filter drivers**: insert into stack; transparent to layer above/below; used for RAID, encryption, virus scan
- **WDM (Windows Driver Model)**: specification for all drivers; port/miniport model for device classes
- Completion via: event signaling, APC to initiating thread, I/O completion ports

**Cache Manager**:
- **Centralized** cache for all I/O (not per-FS)
- Uses VM manager: maps files into kernel virtual space; VM handles paging
- **VACB (Virtual Address Control Block)**: 256KB views; VACB array; per-file VACB index array
- **Fast I/O path**: direct function call without IRP; fails if page not in cache; falls back to IRP
- **Read-ahead**: pattern prediction from last 3 requests; 192KB ahead with SEQUENTIAL_SCAN flag
- **Write-back**: 4–5 second accumulation; write-through available via flag or explicit flush
- DMA interface for network file systems

**Security Reference Monitor (SRM)**:
- Checks process token vs. object ACL on every handle open
- **Access token**: security ID, group IDs, privileges, default ACL; set at login
- **Restricted tokens**: subset of privileges; untrusted code sandboxing
- **Impersonation**: thread token overrides process token for one RPC
- Audit logging for C-2 compliance

**Plug-and-Play Manager**:
- Enumerates devices from bus drivers; loads drivers; assigns resources (IRQ, I/O memory)
- Dynamic reconfiguration: query-stop → stop → reconfigure → start; surprise-remove for hot-unplug

**Power Manager**: standby/hibernate; wake on network/phone/power-button; reduce CPU clock when idle

**Registry**:
- Configuration database; organized in **hives** (files); system hive loaded at boot
- **Last known good**: saved on successful boot; rollback option
- **System restore**: periodic snapshot of hives + driver files

**Booting sequence**:
BIOS → bootstrap loader (MBR) → NTLDR → HAL + kernel + system hive → boot drivers → kernel execution → SMSS (init) → paging files + device drivers → WINLOGON + CSRSS (Win32) → LSASS (security) → services

### 22.4 Environmental Subsystems

- User-mode processes providing OS personality; crash of one does not affect others
- Win32 must not crash (controls all keyboard/mouse/display)
- **MS-DOS**: VDM process; emulates i486 + BIOS + int 21; 620KB memory
- **Win16 (WOW32)**: VDM + Windows-on-Windows; single-threaded; shared address space; shared input queue → one crash blocks all
- **WOW64**: run 32-bit Windows apps on 64-bit Windows; IA64 native execution of IA32 instructions
- **POSIX (Interix)**: full POSIX compliance; PSXSS.EXE server; POSIX permissions on NTFS
- **WINLOGON/LSASS**: secure attention sequence (Ctrl-Alt-Del) → LSASS authenticates → access token; Kerberos for domain auth

### 22.5 NTFS File System

**Internal structure**:
- **Volume** → **clusters** (power-of-2 sectors, default 4KB for large volumes)
- **LCN (Logical Cluster Number)**: disk address; physical offset = LCN × cluster size
- **MFT (Master File Table)**: array of records (1–4KB each); one or more records per file
- **Resident attributes**: stored in MFT record (small files, names, timestamps)
- **Nonresident attributes**: data stored in extents; pointers in MFT record
- **File reference**: 64-bit = 48-bit file number (MFT slot) + 16-bit sequence number (detects stale refs)

**NTFS attributes**: file name, timestamps, security descriptor (ACL), data (unnamed + named streams), object ID

**Directory**: **B+ tree** structure; all paths same depth; entries contain name, file reference, cached size/timestamp

**NTFS metadata files** (first entries in MFT):
| File | Purpose |
|------|---------|
| $MFT | master file table |
| $MFTMirr | first 16 MFT records backup |
| $LogFile | transaction journal |
| $Volume | volume name, version, dirty bit |
| $AttrDef | attribute type definitions |
| . (root) | root directory |
| $Bitmap | cluster allocation bitmap |
| $Boot | boot code + physical MFT address |
| $BadClus | bad cluster tracking |

**Recovery (journaling)**:
- All metadata updates inside **transactions**; redo + undo records written first
- Checkpoint every 5 seconds; records before checkpoint discardable
- After crash: redo committed transactions; undo incomplete ones
- Guarantees: metadata consistency only (not user data, unless extended)
- **Circular log file** with restart area (duplicated)

**Volume management (FtDisk)**:
- **Volume set**: up to 32 partitions concatenated; NTFS extends seamlessly
- **Stripe set (RAID 0)**: 64KB stripes round-robin; parallel I/O
- **Stripe set with parity (RAID 5)**: 7 data + 1 parity stripe per stripe row; parity distributed across disks
- **Mirror set (RAID 1)**: duplicate partition on 2 disks; reads split between mirrors; **duplex** = separate controllers
- **Sector sparing**: hardware bad-sector remapping; **cluster remapping**: software NTFS equivalent

**Compression**: 16-cluster compression units; compressed if result < 16 clusters; transparent to applications  
**Sparse files**: gaps in VCN sequence → zero-filled on read; no disk allocation  
**Encryption**: EFS; system-managed keys; key recovery service  
**Mount points**: symbolic links to volumes; more flexible than drive letters  
**Change journal**: log of file system changes; used by indexing and replication services  
**Volume shadow copies**: copy-on-write snapshots; enables backup of open files; server previous-versions feature

### 22.6 Networking

**Key interfaces**:
- **NDIS**: between data-link and network layers; allows multiple protocols over any adapter
- **TDI**: between transport and session layers; session components use any transport

**Protocols**: SMB/CIFS, NetBIOS, NetBEUI, TCP/IP (with SNMP, DHCP, WINS), PPTP/VPN, NWLink (IPX/SPX), WebDAV, AppleTalk

**Distributed mechanisms**: named pipes (UNC: `\\server\share\path`), mailslots (connectionless broadcast), Winsock, RPC (OSF/DCE standard), MIDL (interface definition + code generation), DCOM

**Remote file access**: application → I/O manager → MUP → redirector → SMB → server driver → local FS → device driver  
**DFS (Distributed File System)**: single namespace over multiple servers; location transparent  
**CSC (Client-Side Caching)**: offline access; sync when reconnected

**Domains**: security boundary; Kerberos realm; domain controllers (all equal, unlike NT 4 primary/backup)  
- **Domain tree**: contiguous DNS namespace; transitive trusts  
- **Forest**: multiple trees; cross-link trusts for performance  
- Trusts: O(n) with transitivity vs. O(n²) without  
- **Active Directory**: LDAP store for domain topology, user accounts, group policy, IntelliMirror

### 22.7 Win32 Programmer Interface

**Object handles**: CreateXXX() → handle; CloseHandle() releases; kernel checks token vs. object ACL at open

**Sharing objects**: (1) inherited handles (bInheritHandle=TRUE + CreateProcess bInheritHandles=TRUE); (2) named objects (CreateXXX with name, OpenXXX with same name); (3) DuplicateHandle()

**Process/thread creation**: `CreateProcess()` → Win32 subsystem notified → executive creates objects → initial thread via APC to loader; `CreateThread()` for additional threads

**Win32 priority classes**: IDLE(4), NORMAL(8), HIGH(13), REALTIME(24)  
**Thread priority offsets**: LOWEST(−2), BELOW_NORMAL(−1), NORMAL(0), ABOVE_NORMAL(+1), HIGHEST(+2), TIME_CRITICAL(15/31), IDLE(1/16)

**IPC**: message posting (async: PostMessage) vs. sending (sync: SendMessage); WM_COPYDATA for data transfer; per-thread input queues (failure of one app cannot block others)

**Memory management**:
- `VirtualAlloc(MEM_RESERVE)` + `VirtualAlloc(MEM_COMMIT)`: two-step virtual memory
- `CreateFileMapping()` + `MapViewOfFile()`: memory-mapped files and shared memory
- `HeapCreate/HeapAlloc/HeapFree`: process heaps; default 1MB heap
- `TlsAlloc/TlsSetValue/TlsGetValue` or `__declspec(thread)`: thread-local storage

---

## Ch23 — Influential Operating Systems

### Feature Migration
- Features originate in large mainframe systems → minicomputers → microcomputers → handhelds
- Path: MULTICS (1965–70, GE645/MIT) → UNIX (1970, PDP-11/Bell Labs) → UNIX-like (1980s, microcomputers) → Linux, Windows, macOS

### Early Systems Timeline

**Dedicated systems**: programmer = operator; single job; manual load; early device drivers

**Batch systems**: professional operators; job batching; **resident monitor** for automatic job sequencing; control cards ($JOB, $FTN, $ASM, $RUN, $END)

**Resident monitor components**: control-card interpreter, loader, device drivers

**Off-line I/O**: card → tape → CPU → tape → printer; reduced CPU I/O bottleneck; replaced by disks

**Spooling**: simultaneous peripheral operations on-line; disk as buffer; overlaps computation of one job with I/O of another; enables multiprogramming

### Atlas (Manchester, ~1960)
- First **demand paging**: drum (main memory) + core (cache); 512-word pages; 32 page frames
- 32-entry associative memory (TLB predecessor)
- **Page replacement**: predict future based on past; replace if t1 > t2+1 (no longer in use); else replace largest t2−t1 (longest until next use)
- Device drivers; system calls via "extra codes"
- Batch + spooling

### XDS-940 (UC Berkeley, 1965)
- **Time-sharing** + paging (relocation, not demand); 16KB virtual → 64KB physical; shared reentrant pages
- User-monitor mode; privileged instruction trapping
- System calls for file creation (256-word blocks on drum; bit-map free space; index blocks for files)
- Process creation with `create subprocess`; tree hierarchy; shared memory for IPC

### THE System (Eindhoven, ~1968)
- Dijkstra's design; layered structure; **semaphore synchronization**
- **Static processes**: fixed set for OS + 5 user processes
- Priority scheduling: recomputed every 2 seconds; inversely proportional to recent CPU
- Software paging via Algol compiler; LRU; 512-word pages; 512KB drum backing
- **Banker's algorithm** for deadlock avoidance

### RC 4000 (Danish, ~1970)
- **OS nucleus (microkernel)** concept: minimal kernel; specific OS built on top
- Round-robin scheduling; message-based IPC (fixed 8-word messages)
- Four primitives: send-message, wait-message, send-answer, wait-answer
- I/O devices treated as processes; device driver converts interrupts to messages

### CTSS (MIT, ~1962)
- First successful **time-sharing**; IBM 7090; 32 users
- **Multilevel feedback queue**: quantum = 2^i time units per level; programs moved down on not finishing
- Initial level based on program size (quantum ≥ swap time)

### MULTICS (MIT/GE/Bell, 1965–70)
- **Time-sharing utility** vision: computing like electricity
- Paged segmentation: 18-bit segment + 16-bit offset; 1KB pages; second-chance replacement
- File system = virtual address space; segments = files; multilevel tree directory
- **Multilevel feedback queue** scheduling
- Protection rings (ring 0–7); access list per file
- ~300,000 lines PL/1; multiprocessor capable

### IBM OS/360 (1964+)
- First attempt at **universal OS** for complete computer family
- JCL (Job Control Language); over-complicated; millions of lines assembly
- OS/MFT (fixed regions) and OS/MVT (variable regions)
- Added virtual memory in OS/VS1 (MVT in VM) → OS/VS2 → MVS (per-user VM)
- **CP/67 + CMS**: virtual machine hypervisor; each user gets own OS; ancestor of modern hypervisors
- TSS/360: failed commercial time-sharing; too big, too slow

### TOPS-20 (DEC, ~1970)
- TENEX (BBN) + DEC hardware pager = DECSYSTEM-20 + TOPS-20
- Advanced command-line with interactive help; most popular time-sharing of its era
- Discontinued 1984; DEC focused on VAX/VMS

### CP/M and MS-DOS
- **CP/M** (Gary Kildall, Digital Research): first "standard" microcomputer OS; 8080; 64KB; text-based
- **MS-DOS**: IBM PC; 8086; Bill Gates; 640KB + extended/expanded; no protected memory; DOS-era standard

### Macintosh OS and Windows
- **Mac OS (1984)**: first consumer GUI; mouse-driven; 400KB floppy
- **Windows (1985+)**: licensed to many vendors; evolved with CPU capabilities
- Both incorporated features from minicomputer and mainframe OSes as CPUs improved

### Mach (CMU, 1986+)
**Three goals**: BSD 4.3 compatibility; modern multiprocessing support; smaller/cleaner kernel

**Architecture evolution**: BSD code inside Mach kernel (through Mach 2.5) → BSD evicted to user-mode servers (Mach 3 = pure microkernel)

**Key Mach features**:
- **Tasks and threads**: lightweight processes; true multiprocessing
- **Port-based IPC**: all communication via message passing to ports; complete protection
- **VM integrated with IPC**: efficient large message handling; shared memory regions
- **Memory objects**: user-space daemons manage backing store; flexible paging
- **Emulation**: multiple OSes (BSD, DOS, Mac) run simultaneously as user servers

**Significance**: OSF/1 basis; NeXT OS basis; macOS/iOS via Darwin; influenced hybrid kernel designs

### MCP (Burroughs) and SCOPE (CDC 6600)
- MCP: first OS written in a **system programming language** (ESPOL); segmentation; multi-CPU
- SCOPE: multi-CPU; well-designed process coordination and synchronization

### Key Evolutionary Lessons
- Features proven on large systems eventually migrate to smaller systems
- Simplicity and real-world fit beat theoretical elegance (MULTICS vs. UNIX)
- Hypervisors (CP/67 concept) have returned as critical infrastructure
- Microkernel ideas (Mach) influence hybrid designs without full adoption overhead

---

## Cross-Cutting Reference

### Algorithm Complexity Summary
| Algorithm | Time | Space |
|-----------|------|-------|
| FIFO page replacement | O(1) | O(n) |
| LRU (with stack) | O(1) amortized | O(n) |
| Optimal | O(n log n) | O(n) |
| Banker's safety check | O(n² × m) | O(n × m) |
| Bully election | O(n²) messages | — |
| 2PC | O(n) messages | — |
| Ricart-Agrawala mutex | 2(n−1) messages/entry | — |

### Key Formulas
| Formula | Definition |
|---------|-----------|
| EAT = α(t\_TLB + t\_mem) + (1−α)(t\_TLB + 2·t\_mem) | Effective access time with TLB |
| τ\_{n+1} = α·t\_n + (1−α)·τ\_n | SJF burst prediction (exponential avg) |
| U\_max = N·(2^(1/N) − 1) | Rate-monotonic utilization bound |
| N = p × q; C = M^e mod N; M = C^d mod N | RSA encryption |

### OS Taxonomy
| Property | Monolithic | Layered | Microkernel | Hypervisor |
|----------|-----------|---------|-------------|-----------|
| IPC overhead | low | medium | high | medium |
| Reliability | lower | higher | highest | high |
| Extensibility | low | medium | high | medium |
| Examples | Linux, Windows XP kernel | THE | Mach, QNX | VMware, Xen |

### Synchronization Primitive Comparison
| Primitive | Use Case | Blocking |
|-----------|---------|---------|
| Spinlock | short critical sections, SMP | busy-wait |
| Mutex/semaphore | longer critical sections | sleep/wake |
| Monitor | object-level sync | sleep/wake |
| Message passing | cross-process/network | configurable |
| RCU (read-copy-update) | mostly-read data | readers never block |

### File Allocation Trade-offs
| Method | Sequential | Random | Fragmentation | Grow |
|--------|-----------|--------|--------------|------|
| Contiguous | fast | fast | external | difficult |
| Linked | slow | very slow | none (internal ptr) | easy |
| FAT | slow | medium | none | easy |
| Indexed (inode) | fast | fast | none | easy (indirect) |

### Deadlock vs. Starvation vs. Livelock
- **Deadlock**: circular wait; processes permanently blocked
- **Starvation**: process indefinitely postponed (not permanently blocked; could run if others cooperate)
- **Livelock**: processes actively responding to each other but making no progress (like two people in a hallway)
- **Priority inversion**: not deadlock; high-priority effectively blocked by low-priority; resolved by priority inheritance
