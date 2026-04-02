## Virtualization: Processes

---

### Process Definition and Components

A **process** is a running program: the OS abstraction of a running program. Components:

| Component | Description |
|-----------|-------------|
| Address space | Memory the process can address (code, stack, heap) |
| Registers | CPU state: PC, stack pointer, general-purpose registers |
| Open files | I/O state maintained by OS |

**Machine state** = everything a program can read or update while running.

---

### Process API (System Calls)

| Call | Function |
|------|----------|
| `fork()` | Create new process (copy of caller); child returns 0, parent gets child PID |
| `exec()` | Replace current process image with new program; does not return on success |
| `wait()` / `waitpid()` | Parent blocks until child exits; prevents zombies |
| `exit()` | Terminate process, return status code |
| `kill()` | Send signal to process |
| `getpid()` | Return process ID |

**fork() + exec() separation**: Allows shell to manipulate environment (redirections, pipes) between fork and exec before the new program loads.

---

### Process States

```
NEW → READY ↔ RUNNING → ZOMBIE
                ↕
             BLOCKED
```

| State | Description |
|-------|-------------|
| New | Being created |
| Ready | Runnable, waiting for CPU |
| Running | Executing on CPU |
| Blocked | Waiting for I/O or event |
| Zombie | Exited but not yet reaped by parent |

---

### Process Control Block (PCB)

OS data structure tracking each process. Contains: PID, state, PC, registers, memory maps, open files, scheduling info, accounting data.

**Process list**: OS maintains list of all PCBs; used by scheduler.

---

### Mechanism: Limited Direct Execution

**Direct execution**: Run program directly on CPU for speed.

**Problem**: How to retain OS control?

**Solution**: Hardware privilege modes + system call interface.

| Mode | Access | Entry |
|------|--------|-------|
| User mode | Restricted subset of instructions | Normal execution |
| Kernel mode | Full hardware access | Trap instruction |

**Trap table**: Set at boot by OS; maps trap numbers to kernel handlers. Hardware consults trap table on any trap/interrupt.

**System call flow**:
1. User calls library wrapper (e.g., `read()`)
2. Library executes trap instruction with syscall number
3. Hardware switches to kernel mode, jumps to kernel trap handler
4. Kernel executes syscall, places result in registers
5. Hardware returns to user mode (return-from-trap)

**Timer interrupt**: Hardware timer fires periodically; forces return to OS even if process never yields. OS regains control, can switch processes.

---

### Context Switch

**Mechanism** (not policy):
1. Timer interrupt fires
2. Hardware saves user registers to kernel stack
3. OS scheduler decides next process
4. OS saves current process registers to PCB
5. OS restores next process registers from PCB
6. Return-from-trap switches to next process

**Two register saves**: (1) hardware saves user registers on interrupt; (2) OS saves kernel registers when switching between kernel contexts.

---

## Virtualization: CPU Scheduling

---

### Scheduling Metrics

| Metric | Formula | Notes |
|--------|---------|-------|
| Turnaround time | T_completion − T_arrival | Performance metric |
| Response time | T_firstrun − T_arrival | Interactivity metric |
| Fairness | — | Tradeoff vs. performance |

---

### Non-Preemptive Schedulers

| Algorithm | Mechanism | Turnaround | Response | Notes |
|-----------|-----------|-----------|---------|-------|
| FIFO (FCFS) | Run in arrival order | Poor (convoy effect) | Poor | Simple |
| SJF (Shortest Job First) | Run shortest job first | Optimal if all arrive together | Poor | Non-preemptive |

**Convoy effect**: Short jobs stuck behind long job in FIFO.

---

### Preemptive Schedulers

| Algorithm | Mechanism | Turnaround | Response | Notes |
|-----------|-----------|-----------|---------|-------|
| STCF (Shortest Time-to-Completion First) | Preempt if new job shorter | Optimal | Poor | Requires knowing job length |
| Round Robin (RR) | Time slice, rotate | Poor | Excellent | Fair, good response |

**Time slice (quantum)**: Must be multiple of timer interrupt period. Shorter = better response, higher context-switch overhead. Amortize overhead: context switch ~1µs, slice ~10ms → <1% overhead.

**RR vs. SJF tradeoff**: RR optimizes response time; SJF/STCF optimizes turnaround. Cannot optimize both simultaneously.

---

### Multi-Level Feedback Queue (MLFQ)

**Goal**: Good turnaround (favor short jobs) AND good response (favor interactive jobs) without knowing job length in advance.

**Rules**:
1. If Priority(A) > Priority(B): A runs
2. If Priority(A) = Priority(B): A and B run in RR
3. New job enters at highest priority
4. If job uses full time allotment at a level: priority reduced
5. After time period S: move all jobs to topmost queue (priority boost)

**Learning job type**:
- Interactive jobs: voluntarily yield before quantum expires → stay at high priority
- CPU-bound jobs: use full quantum → demoted

**Gaming prevention**: Allotment per level (not per quantum); rule 5 (periodic boost) prevents starvation.

**Key parameters**: Number of queues, quantum per level, priority boost interval S, allotment per level.

---

### Proportional-Share Scheduling

**Lottery scheduling**:
- Each process holds tickets; scheduler draws random ticket; winner runs
- Ticket mechanisms: ticket currency (per-job namespace), ticket transfer (donate to server), ticket inflation (trusted processes temporarily raise tickets)
- Randomness avoids pathological cases but may not be fair over short windows

**Stride scheduling**:
- Each process has stride = large_constant / tickets
- Pass counter tracks progress; always run process with lowest pass
- Deterministically fair; global pass counter issue when new process joins (set to current min)

**Linux CFS (Completely Fair Scheduler)**:
- **vruntime**: virtual runtime accumulated by process; incremented at rate proportional to 1/weight
- Always runs process with lowest vruntime
- **sched_latency**: target period to give each process one turn (~48ms); quantum = sched_latency / n
- **min_granularity**: minimum quantum (1ms) prevents too-small slices with many processes
- **Niceness**: maps to weight; nice 0 → weight 1024; each nice unit = ~10% throughput change
- **Red-black tree**: O(log n) process selection; only runnable processes in tree
- New process vruntime = min vruntime of tree (prevents gaming)

---

### Multiprocessor Scheduling

**Cache coherence**: Multiple CPUs with separate caches; hardware snooping (bus-based) or directory-based protocol maintains consistency.

**Cache affinity**: Process runs best on same CPU (warm cache); scheduler should prefer same CPU.

**SQMS (Single Queue Multiprocessor Scheduling)**: One queue for all CPUs.
- Simple, inherently load balanced
- Problems: lock contention (scalability), poor cache affinity

**MQMS (Multi-Queue Multiprocessor Scheduling)**: One queue per CPU.
- Scalable, good cache affinity
- Problem: load imbalance → solution: **migration** (work stealing)

**Work stealing**: Underloaded CPU peeks at other queues; pulls jobs if significantly more loaded. Peek frequency tradeoff: too frequent = overhead, too infrequent = imbalance.

**Linux schedulers**: O(1) (MQMS), CFS (MQMS with domains), BFS (SQMS). CFS uses hierarchical scheduling domains; only migrates between domains when imbalance significant.

---

## Virtualization: Memory

---

### Address Space

**Address space**: OS abstraction presenting each process with private, contiguous memory.

Regions (low to high in typical layout):

| Region | Location | Growth |
|--------|---------|-------|
| Code | Low addresses | Fixed |
| Heap | Above code | Grows up (malloc) |
| Stack | Top of address space | Grows down |

**Goals**: Transparency, efficiency, protection.

---

### Memory API

| Call | Function |
|------|---------|
| `malloc(size)` | Allocate heap memory; returns void* |
| `free(ptr)` | Return heap memory |
| `brk()` / `sbrk()` | Change heap size (used by allocator) |
| `mmap()` | Map file or anonymous memory into address space |

**Common bugs**: Forgetting to allocate, not allocating enough (off-by-one), forgetting to initialize, forgetting to free (memory leak), freeing memory too early (dangling pointer), freeing twice (double free), calling free() incorrectly.

---

### Mechanism: Address Translation

**Hardware-managed MMU** performs address translation on every memory access.

**Base and bounds (dynamic relocation)**:
- Physical address = virtual address + base register
- Bounds register = size of address space
- On violation: protection fault
- Hardware: base/bounds registers (per-CPU), privileged load/store to set them
- OS: save/restore base/bounds on context switch; manage free physical memory; handle violations

**Segmentation**: Multiple base-bound pairs (code, heap, stack segments).

| Segment | Grows | Extra bit |
|---------|-------|-----------|
| Code | + | — |
| Heap | + | — |
| Stack | − | Grows-negative bit |

Translation: Extract segment bits from VA → look up segment's base/bounds → add offset.

**Segmentation problems**: External fragmentation (variable-size segments leave holes); compaction expensive.

---

### Paging

**Key insight**: Divide address space into fixed-size **pages** (typically 4KB); divide physical memory into fixed-size **frames**. Eliminates external fragmentation.

**Virtual address**: VPN (virtual page number) | offset

**Page table**: Per-process array indexed by VPN → PTE (page table entry) containing PFN (physical frame number) + protection bits.

**PTE bits**:

| Bit | Meaning |
|-----|---------|
| Valid | Page in use |
| Present | Page in physical memory (vs. swapped) |
| Dirty | Page modified since last written to disk |
| Reference/Accessed | Page recently accessed |
| Protection (R/W/X) | Read/write/execute permissions |

**Linear page table cost**: For 32-bit AS, 4KB pages, 4-byte PTEs: 2^20 entries × 4 = 4MB per process.

---

### TLB (Translation Lookaside Buffer)

**Hardware cache** of recent VPN→PFN translations. On every memory access:
1. Check TLB for VPN
2. Hit: extract PFN, form PA, access memory (fast path)
3. Miss: walk page table (hardware or software), load TLB, retry

**TLB coverage**: Working set must fit in TLB for good performance. TLB typically 32–1024 entries, fully associative.

**Context switch**: TLB must be flushed (or use ASIDs — Address Space IDs — to tag entries per process, avoiding flush).

**TLB hit rate**: High for loops, arrays (spatial locality); poor for large random-access structures.

**Software-managed TLB**: OS handles TLB miss; raises TLB miss exception; OS walks page table and loads TLB entry. Flexible but OS must avoid TLB misses during handler.

---

### Advanced Paging

**Multi-level page tables**: Page the page table itself.

```
VA: [VPN1 | VPN2 | offset]
     → page dir entry (valid?) → page table page → PTE → PFN
```

- Only allocate page table pages for regions in use
- Cost: extra memory accesses on TLB miss (2 for 2-level, 3 for 3-level)
- x86-64: 4-level page tables (CR3 → PGD → PUD → PMD → PTE)

**Inverted page table**: One entry per physical frame; hash VPN → frame entry. Saves memory; complex lookup.

**Swapping**: Pages can reside on disk. On access to non-present page: **page fault** → OS page fault handler fetches page from swap space → updates PTE → restarts instruction.

---

### Swapping Mechanisms

**Swap space**: Reserved disk area for evicted pages.

**Page fault handler**:
1. Check PTE valid bit (if invalid: segfault)
2. If valid but not present: page is swapped out
3. Find free frame (evict if necessary)
4. Issue disk read for page
5. Update PTE: PFN + present bit
6. Restart faulting instruction

**Eviction trigger**: OS maintains free list. High watermark (HW) and low watermark (LW): when free < LW, background **page daemon** evicts until free > HW.

---

### Page Replacement Policies

| Policy | Mechanism | Miss rate | Notes |
|--------|-----------|---------|-------|
| Optimal (MIN) | Evict page used farthest in future | Lowest possible | Not implementable; used as benchmark |
| FIFO | Evict oldest loaded page | High | Simple; Belady's anomaly (more frames → more misses) |
| LRU | Evict least recently used | Near-optimal with locality | Requires tracking access times |
| Clock (approx LRU) | Use reference bit; advance hand; clear bits, evict on 0 | Good | Practical approximation |
| LFU | Evict least frequently used | Poor for scan workloads | — |

**Belady's anomaly**: Only FIFO (and similar non-stack algorithms) can have more misses with more frames. LRU, OPT are stack algorithms (immune).

**Thrashing**: Working set > available memory → system spends more time paging than executing. Solutions: reduce multiprogramming, buy more RAM, working-set model.

**Clock algorithm details**:
- Clock hand sweeps frames in order
- On eviction candidate: if reference bit = 1, clear it and advance; if = 0, evict
- Dirty pages require extra disk write before eviction

---

## Concurrency: Threads

---

### Thread Abstraction

**Thread**: Unit of execution within a process. Shares address space (code, heap, globals) but has private: stack, registers, PC.

**Why threads?**
1. Parallelism on multicore: divide work across cores
2. Avoid blocking: while one thread waits for I/O, another runs
3. Lower creation cost vs. processes (no new address space)

**Thread vs. process**: Threads share memory (fast communication, but races possible); processes have separate memory (slower IPC, but natural isolation).

---

### POSIX Thread API

| Call | Function |
|------|---------|
| `pthread_create(thread, attr, func, arg)` | Create thread running func(arg) |
| `pthread_join(thread, retval)` | Wait for thread to finish; get return value |
| `pthread_exit(retval)` | Exit current thread |
| `pthread_mutex_lock(m)` | Acquire mutex (block if held) |
| `pthread_mutex_unlock(m)` | Release mutex |
| `pthread_mutex_trylock(m)` | Acquire if available; return error if not |
| `pthread_cond_wait(c, m)` | Release mutex, sleep on condition; reacquire mutex on wake |
| `pthread_cond_signal(c)` | Wake one thread waiting on condition |
| `pthread_cond_broadcast(c)` | Wake all threads waiting on condition |

---

### Race Condition and Critical Section

**Race condition**: Outcome depends on timing of thread execution.

**Critical section**: Code accessing shared resource that must not be executed concurrently.

**Atomicity requirement**: Read-modify-write sequences must be atomic. Example: `counter++` = load + add + store (three instructions); interleaving causes lost updates.

**Indeterminate program**: Program with races produces non-deterministic results.

---

### Locks

**Lock**: Mutual exclusion primitive. States: unlocked (free) / locked (held by one thread).

**Requirements for good lock**:
1. Mutual exclusion: only one thread in critical section
2. Fairness: no thread starves waiting for lock
3. Performance: low overhead (uncontended and contended cases)

**Implementations**:

| Approach | Mechanism | Problem |
|----------|-----------|---------|
| Disable interrupts | Turn off timer interrupt | Only works on single CPU; no preemption = no OS control |
| Spin lock (test-and-set) | Atomic exchange; spin until 0 | Wastes CPU while spinning; starvation possible |
| Compare-and-swap (CAS) | Atomic CAS instruction | More powerful; used in lock-free structures |
| Fetch-and-add (ticket lock) | Ticket + turn counters | Ensures fairness (FIFO ordering) |
| Two-phase lock | Spin briefly, then yield | Reduces spin waste; heuristic |

**Test-and-set**: `int TestAndSet(int *ptr, int new) { old = *ptr; *ptr = new; return old; }` (atomic). Lock: while(TestAndSet(&flag, 1) == 1) spin;

**Yielding spin lock**: Instead of spinning, call `yield()` to give up CPU. Fixes spin waste on single CPU; many threads = still many context switches.

**Queue-based lock (Solaris/Linux)**: Spin fails → add to queue → park (sleep). Waker unparks next in queue. Avoids starvation; avoids wasted spin. Race: must check if lock still held before park (Solaris: `setpark()` guard).

**Linux futex**: Fast userspace mutex. Fast path: atomic CAS in user space (no syscall). Slow path: `futex_wait(addr, val)` — sleep only if *addr==val. Wake: `futex_wake(addr, 1)`.

---

### Condition Variables

**Problem solved**: Thread needs to wait for condition to become true (not just mutual exclusion).

**Canonical usage pattern**:
```
// Producer
lock(m)
while (count == MAX) cond_wait(full, m)
put(item)
cond_signal(empty)
unlock(m)

// Consumer
lock(m)
while (count == 0) cond_wait(empty, m)
item = get()
cond_signal(full)
unlock(m)
```

**Why while, not if**: Spurious wakeups; condition may have changed before this thread acquires lock.

**Why two condition variables** (full + empty): With one CV, a producer might wake a producer (not a consumer), causing deadlock.

**Mesa semantics**: Signal is a hint; signaled thread must re-check condition. (Hoare semantics: signaler yields to signaled thread immediately — not used in practice.)

---

### Semaphores

**Semaphore**: Integer variable with two atomic operations.

| Operation | Effect |
|-----------|--------|
| `sem_wait(s)` (P) | Decrement; if negative, sleep |
| `sem_post(s)` (V) | Increment; wake one sleeper if any |

**Initialization value determines semantics**:

| Init value | Use |
|------------|-----|
| 1 | Binary semaphore (mutex) |
| 0 | Ordering/signaling (parent waits for child) |
| N | Resource counting (allow N concurrent) |

**Producer-consumer with semaphores** (correct solution):
- `empty = N` (buffer slots available)
- `full = 0` (items available)
- Mutex for buffer access
- Consumer: wait(full), lock, get, unlock, post(empty)
- Producer: wait(empty), lock, put, unlock, post(full)

**Reader-writer lock**: Readers share; writers exclusive.
- Writer: acquire write lock (wait for all readers to finish)
- Reader: increment reader count; last reader releases write lock

**Dining philosophers**: Circular deadlock avoidance: one philosopher picks up forks in reverse order.

---

### Common Concurrency Bugs

**Non-deadlock bugs** (97% of studied bugs):

| Type | Description | Fix |
|------|-------------|-----|
| Atomicity violation | Assumed-atomic sequence interrupted | Add lock around sequence |
| Order violation | Assumed ordering not enforced | Use condition variable or semaphore |

**Deadlock conditions** (all four must hold):
1. Mutual exclusion
2. Hold-and-wait
3. No preemption
4. Circular wait

**Deadlock prevention**:

| Condition | Prevention |
|-----------|-----------|
| Circular wait | Impose total lock ordering; always acquire in same order |
| Hold-and-wait | Acquire all locks atomically at once |
| No preemption | `trylock()` and release all if any fails; retry |
| Mutual exclusion | Lock-free data structures (avoid locks entirely) |

**Deadlock avoidance**: Banker's algorithm (impractical — requires knowing future lock requests).

**Deadlock detection**: Allow deadlock; detect cycle in resource allocation graph; recover by killing process.

---

### Event-Based Concurrency

**Event loop**: Single thread; blocks on `select()` / `poll()` / `epoll()`; dispatches handlers for ready events.

**select()**: Returns set of file descriptors ready for read or write. Handler runs to completion (no preemption by other handlers).

**Advantages**: No race conditions (single thread); no locks; no context switches.

**Disadvantages**:
- Blocking system calls stall entire loop (use async I/O or thread pool for blocking calls)
- Does not use multiple CPUs (must run multiple event loops + shared state protection)
- Programming model is complex (callback hell, manual state management)

**State management**: Without threads, programmer must manage state manually (continuation pattern) that threads maintain implicitly on the stack.

---

## Persistence: Storage Devices

---

### Hard Disk Drive (HDD) Internals

| Component | Function |
|-----------|---------|
| Platter | Rotating magnetic disk |
| Track | Concentric ring of sectors on platter |
| Sector | Smallest addressable unit (512 bytes traditionally, 4KB "Advanced Format") |
| Head | Read/write element on arm |
| Arm | Moves heads radially |
| Spindle | Motor driving platter rotation |

**Rotation rates**: 7200 RPM typical → 8.33ms per rotation.

**I/O time components**:
1. **Seek time**: Move arm to correct track (0.5–2ms for nearby tracks; 5–10ms average; 20ms worst)
2. **Rotational latency**: Wait for sector to rotate under head (0–8.33ms; average = half rotation = 4ms at 7200 RPM)
3. **Transfer time**: Time for sector to pass under head (small fraction of ms)

**T_I/O = T_seek + T_rotation + T_transfer**

**Disk scheduling**: OS reorders I/O requests to minimize seek and rotation.

| Algorithm | Mechanism | Problem |
|-----------|-----------|---------|
| SSTF (Shortest Seek Time First) | Service nearest track first | Starvation of far requests |
| SCAN (elevator) | Sweep back and forth | Far tracks wait longer |
| C-SCAN | Sweep one direction, reset to 0 | More uniform wait |
| SPTF (Shortest Positioning Time First) | Min seek + rotation | Optimal; requires disk knowledge |

**Modern disks**: Track buffers (cache); command queuing (NCQ — disk reorders internally); zoned bit recording (outer tracks have more sectors); zone-based geometry hidden from OS.

---

### RAID (Redundant Array of Inexpensive Disks)

**Goals**: Capacity, performance, reliability. Presents as single large disk.

| RAID Level | Layout | Capacity | Reliability | Read Perf | Write Perf |
|------------|--------|---------|------------|---------|-----------|
| RAID-0 (striping) | Chunks distributed round-robin | N disks | 0 (any disk failure = loss) | N × | N × |
| RAID-1 (mirroring) | Each block on 2 disks | N/2 disks | 1 disk failure per mirror pair | N × (sequential) / parallel random | 1 × |
| RAID-4 (parity) | N−1 data + 1 parity disk | N−1 disks | 1 disk | N−1 × sequential | Parity disk bottleneck |
| RAID-5 (rotating parity) | Parity rotated across disks | N−1 disks | 1 disk | N−1 × sequential / N × random | ~N/4 × (small writes) |

**Chunk size**: Small → fine-grained striping, good for small random, bad positioning; Large → good locality, less parallelism.

**Parity computation**: XOR of all data disks. To update: either full-stripe write (read all, compute, write) or additive parity (read old data, old parity; XOR; write new data + parity = 2 reads + 2 writes).

**RAID-5 small write penalty**: 4 I/Os per write (read old data + read old parity + write new data + write new parity).

**RAID-DP**: NetApp uses two parity disks; survives two simultaneous failures (important during reconstruction when LSE probability high).

---

## Persistence: File Systems

---

### File System Interface

**Key abstractions**: Files (named byte arrays) and directories (mappings of names to inodes).

**File descriptor**: Per-process integer referencing open file. Kernel maintains per-process open file table + system-wide open file table.

**System calls**:

| Call | Function |
|------|---------|
| `open(path, flags, mode)` | Open file; return fd |
| `close(fd)` | Close fd |
| `read(fd, buf, n)` | Read n bytes from current offset |
| `write(fd, buf, n)` | Write n bytes at current offset |
| `lseek(fd, offset, whence)` | Move file offset |
| `fsync(fd)` | Flush to stable storage |
| `stat(path, statbuf)` | Get file metadata |
| `fstat(fd, statbuf)` | stat by fd |
| `rename(old, new)` | Atomic rename |
| `unlink(path)` | Remove directory entry; decrement link count |
| `link(old, new)` | Create hard link (new directory entry pointing to same inode) |
| `symlink(target, linkname)` | Create symbolic link |
| `mkdir(path, mode)` | Create directory |
| `rmdir(path)` | Remove empty directory |
| `opendir(path)` | Open directory for reading |
| `readdir(dirp)` | Read next entry from directory |
| `chmod(path, mode)` | Change permission bits |
| `chown(path, owner, group)` | Change owner |
| `mount(dev, dir, fstype, flags, data)` | Mount file system |

**File offset**: Per open-file-description (not per-fd); two fds from same `open()` call share offset; fds from `dup()` share offset; fork'd children share offset with parent.

**Hard links**: Multiple directory entries pointing to same inode. Inode tracks link count; `unlink()` decrements; data freed when link count reaches 0.

**Symbolic links**: Separate file type storing pathname text. Dangling reference possible if target deleted. Cannot hard link to directories or across file systems.

**Permission bits**: `rwxrwxrwx` = owner/group/other. Execute bit: files = runnable; directories = traversable (`cd`-able). Octal notation: `chmod 755 file`.

**TOCTTOU** (Time of Check to Time of Use): Race between `stat()` check and subsequent operation. Mitigate with `O_NOFOLLOW` flag.

---

### File System Implementation (vsfs)

**On-disk layout** (64-block example):

```
| Superblock | inode bitmap | data bitmap | inodes (5 blocks) | data (56 blocks) |
|     S      |     ib       |     db      |    i0 ... i4      |  d0 ... d55      |
```

**Superblock contents**: FS size, inode count, data block count, inode table location, magic number.

**Inode** (~128–256 bytes per inode):

| Field | Description |
|-------|-------------|
| mode | File type + permissions |
| uid / gid | Owner |
| size | Bytes in file |
| atime / ctime / mtime | Access / change / modification time |
| links_count | Hard link count |
| blocks | Block count |
| block pointers | Array of 15 pointers (see below) |

**Multi-level index** (15 pointers in inode):

| Pointer | Covers | Blocks at 4KB |
|---------|--------|--------------|
| 12 direct | 12 blocks directly | 12 |
| 1 indirect | 1024 block pointers | 1,024 |
| 1 double indirect | 1024 × 1024 | 1,048,576 |
| 1 triple indirect | 1024³ | ~1 billion |

**Max file size** (4KB blocks, 4-byte pointers): ~4GB via double indirect.

**Extent alternative**: (block pointer + length) pair; more compact for sequential files; less flexible.

**Directory on-disk format**: Sequence of `(inum, reclen, strlen, name)` entries. Deleted entries marked with reserved inode 0. Entries may have holes.

**Free space tracking**: Inode bitmap (1 bit per inode) + data bitmap (1 bit per data block). Pre-allocation of contiguous runs on file creation.

**File read I/O path** (reading `/foo/bar`):
1. Read root inode (inode #2)
2. Read root directory data block → find `foo`'s inode number
3. Read `foo`'s inode
4. Read `foo`'s directory data → find `bar`'s inode number
5. Read `bar`'s inode
6. Each `read()` → read inode (update atime) + read data block

**File write I/O count**: Each `write()` = 5 I/Os: read data bitmap + write data bitmap + read inode + write inode + write data block.

**File creation I/O count**: 10+ I/Os: inode bitmap (read + write), new inode (write), directory data (read + write), directory inode (update).

**Bitmaps only on allocation**: Reads do not access bitmaps. Bitmaps only needed during allocation of new blocks/inodes.

**Caching**: Unified page cache (VM pages + FS pages). Write buffering 5–30 seconds; `fsync()` bypasses buffering. Benefits: batch writes, schedule I/O, avoid redundant writes. Risk: data loss on crash.

---

### FFS (Fast File System)

**Old UNIX FS problems**: 2% disk bandwidth utilized; data and inodes far apart; fragmentation from free list; 512-byte blocks too small.

**FFS solution: cylinder groups** (or block groups in modern disks — consecutive address ranges).

**Each block group contains**:
```
| superblock copy | inode bitmap | data bitmap | inodes | data blocks |
```

**Placement policies**:

| What | Policy |
|------|--------|
| New directory | Place in group with fewest directories AND most free inodes |
| File inode + data | Same group as parent directory |
| Files in same dir | Same group |
| Large files (after 12 direct) | Spread across groups in 1024-block (4MB) chunks |

**Large file exception rationale**: Prevent one group filling up and breaking locality for other files.

**Amortization formula**: To achieve fraction F of peak bandwidth Rpeak with positioning time Tposition:

```
D = (F / (1 − F)) × Rpeak × Tposition
```

Example: 40MB/s peak, 10ms seek, F=0.5 → D = 409.6 KB chunk minimum.

**Sub-blocks**: 512-byte allocatable units for small files; libc buffers writes to 4KB to avoid small-block I/O overhead.

**FFS usability additions**: Long file names, symbolic links, atomic `rename()`.

**Access locality** (SEER traces): ~40% of accesses to same file or same-directory file; most accesses short distances in directory tree.

---

### Crash Consistency

**The problem**: File append requires 3 writes: inode (I[v2]), data bitmap (B[v2]), data block (Db). Power loss between any two writes = inconsistency.

**Six crash scenarios**:

| Writes Completed | Problem |
|-----------------|---------|
| Only Db | Safe but lost write (inode still points to old block) |
| Only I[v2] | Inode points to garbage block + space inconsistency |
| Only B[v2] | Space leak (bit set but no inode references block) |
| I[v2] + B[v2] not Db | Garbage data read from new block |
| I[v2] + Db not B[v2] | Inconsistency (inode says block used, bitmap says free) |
| B[v2] + Db not I[v2] | Orphaned block (bitmap says used, nothing points to it) |

**fsck (file system check)**:

| Phase | Action |
|-------|--------|
| Superblock | Sanity checks |
| Free blocks | Scan all inodes/indirect blocks → rebuild bitmaps |
| Inode state | Validate each inode's fields |
| Link counts | Scan directory tree; move orphans to `lost+found` |
| Duplicate pointers | Detect two inodes pointing to same block |
| Bad pointers | Detect out-of-range block pointers |
| Directory checks | Validate `.` and `..` entries |

**fsck weakness**: O(disk size) scan even for 3-block update; unacceptably slow for large disks.

---

### Journaling (Write-Ahead Logging)

**Principle**: Write log entry describing intended changes before overwriting structures. On crash, replay log.

**Data journaling protocol** (full journal):

| Step | Action | Wait? |
|------|--------|-------|
| 1 | Write TxB + I[v2] + B[v2] + Db to journal log | Yes (before step 2) |
| 2 | Write TxE (transaction end) atomically | Yes (commit point) |
| 3 | Checkpoint: write I[v2] + B[v2] + Db to final locations | — |
| 4 | Free: mark transaction as freed in journal superblock | — |

**TxB**: Transaction begin marker + sequence number.
**TxE**: Transaction end marker; must be single 512-byte sector (disk guarantees atomic sector write).

**Why not write all 5 blocks at once**: Internal disk reordering could write TxE before data blocks → corrupt transaction.

**Recovery**: Scan log; replay all committed transactions in order (**redo logging**); O(log size).

**Batching**: Buffer multiple FS updates into one global transaction to reduce journal write traffic.

**Circular log**: Journal superblock records oldest and newest non-checkpointed transaction.

**Checksum optimization (ext4)**: Include data checksum in TxB and TxE → write entire transaction at once without barrier; if mismatch on recovery, discard transaction as uncommitted.

**Metadata journaling (ordered mode)**:

| Step | Action | Notes |
|------|--------|-------|
| 1 | Write data to final location | Must complete before step 2 |
| 2 | Journal metadata write (TxB + I[v2] + B[v2]) | — |
| 3 | Journal commit (TxE) | — |
| 4 | Checkpoint metadata | — |
| 5 | Free | — |

**Rule**: Write the pointed-to object (data) before the object that points to it (metadata).

**Metadata journaling**: Most common mode. Used by: Windows NTFS, SGI XFS, Linux ext3 (ordered), Linux ext4.

**Block reuse problem**: Journal may replay stale directory data into reused blocks. Solution: **revoke records** in log indicate blocks not to be replayed.

**Recovery time comparison**:

| Method | Recovery complexity |
|--------|-------------------|
| fsck | O(disk size) |
| Journaling | O(log size) |

**Other consistency approaches**:

| Approach | Mechanism | Notes |
|----------|-----------|-------|
| Soft Updates | Careful ordering of writes; no journal | Complex to implement; no truncation on crash |
| Copy-on-Write (ZFS, btrfs) | Never overwrite; write new copy; atomic root pointer flip | Elegant; naturally consistent |
| Backpointer-based (BBC) | Lazy consistency via backpointers | Simple but slow to detect inconsistency |
| Optimistic crash consistency | Transaction checksum + generalized journal | Fewer I/Os than traditional journaling |

---

### Log-Structured File Systems (LFS)

**Motivation**:
1. Memory growing → reads mostly from cache → writes dominate FS traffic
2. Sequential I/O >> random I/O (seek costs not improving as fast as bandwidth)
3. FFS still has many short seeks for metadata updates
4. RAID small-write problem

**LFS principle**: Buffer all updates in memory; write sequentially to disk as **segments**; never overwrite in place.

**Segment size formula** (same as FFS amortization):
```
D = (F / (1 − F)) × Rpeak × Tposition
```
Example: 100 MB/s peak, 10ms positioning, F=0.9 → D = 9 MB segments.

**Inode map (imap)**: Maps inode number → current disk address. Stored in chunks near new writes (not at fixed location).

**Checkpoint region (CR)**: Fixed disk location(s) pointing to all current imap chunks. Updated ~every 30 seconds. Two CRs at disk ends (alternate writes); timestamp-based consistency detection.

**LFS read path**:
1. Read CR → get imap chunk locations
2. Read relevant imap chunks (cached in memory after first CR read)
3. Read inode → read data blocks
Same number of I/Os as traditional FS in common case.

**Directory handling**: Same (name, inode number) structure. Imap solves recursive update problem: directory entry doesn't change when inode moves to new location on disk; only imap updated.

**Garbage collection**: Old versions of blocks accumulate; LFS cleaner:
1. Read M segments
2. Find live blocks (see liveness check)
3. Write live blocks to N new segments (N < M)
4. Free old M segments

**Block liveness check**:
- Segment summary block stores (inode_number, file_offset) per block
- Check imap → get current inode address
- Check inode[offset] == this block's disk address → live if match

**Version numbers**: Stored in imap and segment summary. Allows short-circuit of liveness check: if imap version ≠ segment version, block is dead (file deleted or truncated).

**Cleaning policy**:
- Clean **cold segments** sooner: stable data, few dead blocks but won't gain more dead blocks
- Defer **hot segments**: many blocks becoming dead soon (clean later = more dead = less work)

**Crash recovery**: Roll forward from last CR: read segments written after last CR, reconstruct missed imap updates.

**LFS used in**: NetApp WAFL, Sun ZFS, Linux btrfs, modern SSD FTL (flash translation layer).

**LFS downside**: Cleaning overhead and write amplification (controversial in original evaluation).

---

### Flash-Based SSDs

**NAND flash**: Charge level in transistor represents bits.

**Cell types**:

| Type | Bits/cell | P/E cycles | Speed |
|------|----------|-----------|-------|
| SLC | 1 | ~100,000 | Fastest |
| MLC | 2 | ~10,000 | Moderate |
| TLC | 3 | ~4,500 | Slowest, highest density |

**Organization hierarchy**: Chip → banks/planes → **erase blocks** (128KB–2MB) → **pages** (1KB–8KB, typically 4KB).

**Flash operations**:

| Operation | Granularity | Latency | Notes |
|-----------|-------------|---------|-------|
| Read | Page | 10–75 µs | True random access, uniform latency |
| Program (write) | Page | 200–1350 µs | Only to ERASED pages |
| Erase | Block | 1500–4500 µs | Sets all bits to 1 |

**Page state machine**:
```
INVALID → (erase block) → ERASED → (program) → VALID
```
Must erase entire block to return VALID pages to ERASED state.

**Wear out**: Each P/E cycle accumulates charge; at threshold, block becomes permanently unusable.

**Disturbance**: Neighboring pages may have bits flipped during reads or programs.

---

### Flash Translation Layer (FTL)

**Purpose**: Present standard block device interface atop raw flash.

**Direct mapping (worst approach)**: Every write → full block erase + copy all pages + program. Terrible write amplification.

**Log-structured FTL**:
- Append writes to next free page in current block
- Maintain logical→physical mapping table in memory
- Erase blocks lazily when all pages dead
- Naturally enables wear leveling

**Garbage collection**:
1. Find block with dead pages
2. Read live pages
3. Write live pages to log
4. Erase old block

Ideal candidate = block where all pages are dead (no copy needed).

**TRIM command**: File system notifies SSD which logical blocks are deleted → SSD can exclude from GC (no need to copy dead data during collection).

**Overprovisioning**: Extra raw capacity → more blocks → less frequent GC → lower write amplification.

**Mapping table memory cost**: 1TB SSD, 4KB pages → 256M entries × 4 bytes = **1GB RAM** for mapping table.

**Mapping granularities**:

| Approach | Memory cost | Write amplification | Notes |
|----------|------------|-------------------|-------|
| Page-level mapping | High (1 pointer per page) | Low | Simple, best performance |
| Block-level mapping | Low (1 pointer per block) | High (small writes → read-modify-write) | — |
| Hybrid mapping | Medium | Medium | Log table (per-page) + data table (per-block) |

**Hybrid mapping merge operations**:

| Merge type | Condition | Cost |
|-----------|-----------|------|
| Switch merge | Log block has sequential pages in same order as data block | Best — single pointer swap |
| Partial merge | Some pages updated | Read remaining from old data block |
| Full merge | Pages from many data blocks | Worst — gather from multiple blocks |

**Wear leveling**: Periodically migrate long-lived cold data to ensure all blocks age evenly (prevents some blocks dying while others barely used).

**Performance comparison**:

| Device | Random read | Random write | Sequential |
|--------|------------|-------------|-----------|
| SSD | 222–287 MB/s | 39–103 MB/s | Comparable |
| HDD | ~2 MB/s | ~2 MB/s | ~200 MB/s |

**Cost**: SSD ~$0.60/GB vs HDD ~$0.05/GB (10× premium) → tiered storage common.

---

### Data Integrity and Protection

**Failure models**:

| Model | Description |
|-------|-------------|
| Fail-stop | Disk either works or fails completely; detectable |
| Fail-partial | Disk partially fails: some sectors return errors (LSE) or corrupt data (silent) |

**Latent Sector Error (LSE)**: Detectable (disk returns error); caused by head crash, cosmic rays; handled by in-disk ECC. Frequency: cheap drives 9.4%, enterprise 1.4% over 3 years.

**Silent data corruption**: Undetectable by disk (ECC passes); caused by buggy firmware, bus corruption. Frequency: cheap 0.5%, enterprise 0.05%.

**LSE handling**: RAID redundancy; RAID-DP (two parity disks) survives LSE during reconstruction.

**Checksums**: Small summary (4–8 bytes) computed over block data; stored with data; verified on read.

**Checksum functions**:

| Function | Mechanism | Detects | Misses |
|----------|-----------|---------|--------|
| XOR | XOR all bytes | Single-bit errors | Paired bit flips in same position across rows |
| Addition | 2's complement sum | — | Data reordering |
| Fletcher | s1 = (s1 + di) mod 255; s2 = (s2 + s1) mod 255 | Single-bit, double-bit, many burst errors | — |
| CRC | Binary modulo with polynomial k | Widely used in networking | — |

**Checksum collision**: Two different data blocks produce same checksum (unavoidable — many→few mapping). Rare in practice.

**Checksum layout options**:
1. Per-sector (520-byte sectors = 512 data + 8 checksum)
2. Packed into separate checksum sectors preceding data sectors

**Misdirected write detection**: Add physical identifier (disk number + block offset) to checksum metadata. On read, if stored physical ID ≠ actual location → misdirected write detected.

**Lost write detection**: Old data has valid checksum → checksum alone cannot detect.
- Solution 1: Read-after-write (doubles I/Os)
- Solution 2: ZFS-style inode checksums (inode stores checksum of data block → if data block was never written, inode checksum won't match)

**Scrubbing**: Periodic background reads of entire disk to check all checksums; catches corruption before all copies fail. Typically nightly or weekly.

**Overhead summary**:

| Type | Cost |
|------|------|
| Space | 8 bytes per 4KB block = 0.19% |
| CPU | Checksum computation (combine with memory copy for efficiency) |
| I/O | Extra reads for separate checksum sectors; scrubbing reads |

---

## Persistence: Distributed Systems

---

### Distributed Systems Fundamentals

**Core challenge**: Build reliable systems from unreliable components (machines, disks, networks, software all fail).

**Packet loss sources**: Bit corruption, link/router failure, router/endpoint buffer overflow.

**Communication primitives**:

| Protocol | Reliability | Notes |
|----------|------------|-------|
| UDP | Unreliable | Includes basic checksum; good for latency-sensitive apps |
| TCP | Reliable, in-order | Congestion control; adds overhead |

**Reliable messaging requirements**:
1. **ACK**: Receiver confirms receipt
2. **Timeout + retry**: Sender retransmits if no ACK received
3. **Sequence numbers**: Detect and discard duplicates

**Exponential backoff**: After timeout, double wait before retry; prevents overloading failed server.

**End-to-end argument**: Reliability must be verified at application layer; lower layers can help but cannot guarantee correctness.

---

### Remote Procedure Call (RPC)

**Goal**: Make remote calls look like local function calls.

**Components**:

| Component | Function |
|-----------|---------|
| Stub compiler | Generates client stub + server stub from interface definition |
| Client stub | Marshal args → send → wait → unmarshal return |
| Server stub | Receive → unmarshal → call function → marshal → send reply |
| Thread pool | Server handles concurrent requests |

**Marshaling/serialization**: Pack arguments into contiguous byte buffer for transmission.

**Byte ordering**: Big-endian vs. little-endian mismatch between machines. XDR (eXternal Data Representation) provides canonical format in Sun RPC.

**RPC uses UDP** (not TCP): Avoids extra ACK round-trips; RPC layer handles reliability at application level.

**Async RPC**: Send and return immediately; retrieve results later. Enables pipelining of multiple calls.

**DSM (Distributed Shared Memory)**: Failed approach; page-fault-based remote memory; poor failure semantics; programmers must avoid communication.

---

### NFS (Sun Network File System)

**Design goal**: Simple and fast server crash recovery via **stateless protocol**.

**File handle**: `(volume ID | inode number | generation number)`. Generation number prevents stale handle reuse after inode recycling.

**Key NFS protocol messages**:

| Message | Arguments | Returns |
|---------|----------|---------|
| LOOKUP | dir FH + name | file FH + attributes |
| READ | FH + offset + count | data + attributes |
| WRITE | FH + offset + count + data | attributes |
| GETATTR | FH | attributes |
| CREATE | dir FH + name + attrs | file FH + attrs |
| MKDIR | dir FH + name + attrs | dir FH + attrs |
| REMOVE | dir FH + name | — |
| RMDIR | dir FH + name | — |
| READDIR | dir FH | entries |

**Stateless design**: Each request is self-contained; server holds no client state. Crash recovery = restart + clients retry. Simple and robust.

**Idempotent operations**: LOOKUP, READ, WRITE (repeating has same effect). Client retries on timeout handle all failure cases uniformly.

**Non-idempotent example**: MKDIR (second mkdir of existing directory fails). "Perfect is the enemy of the good."

**Client-side caching**:
- Reads cached in client memory
- Write buffering decouples `write()` latency from network

**Cache consistency — update visibility**: **Flush-on-close** (close-to-open) semantics; client flushes dirty pages to server on `close()`.

**Cache consistency — stale cache**: Client sends GETATTR before using cached data to check modification time. **Attribute cache** with 3-second TTL reduces GETATTR flood.

**Server write requirement**: Must commit to stable storage before returning success. Otherwise: write buffer + crash = data loss.

**Server battery-backed RAM** (NetApp): Enables fast write reply without immediate disk write.

**VFS/Vnode layer**: Pluggable file system interface introduced by Sun; enables multiple FS implementations in same OS kernel.

---

### AFS (Andrew File System)

**Design goal**: Scalability — support more clients per server (designed at CMU).

**Key differentiator**: **Whole-file caching** on client's local disk (not just memory blocks like NFS).

**AFSv1 problems**:
1. Full pathname traversal on server → CPU cost
2. Excessive TestAuth validation messages
3. Load imbalance, per-client server processes

**AFSv2 improvements**:

| Feature | Mechanism |
|---------|-----------|
| FID (File Identifier) | volume ID + file ID + uniquifier; replaces full pathname |
| Local pathname traversal | Client walks path one component at a time |
| Callback | Server promise to notify client when cached file changes |
| Callback on directories | Subsequent opens entirely local |

**AFS open/close semantics**:
1. `open()`: Fetch entire file from server + establish callback
2. `read()`/`write()`: Entirely local operations
3. `close()`: Flush modified file to server; break callbacks of all other caching clients

**Cache consistency**:

| Scenario | Behavior |
|----------|---------|
| Cross-machine reads | Valid if callback not broken; local otherwise |
| Cross-machine updates | Visible at `close()` (flush to server + callback break) |
| Same-machine access | Immediate visibility (standard UNIX semantics) |
| Concurrent cross-machine writes | Last-writer-wins (last-closer-wins); entire file written atomically |

**AFS vs. NFS concurrent writes**: AFS last-closer wins — entire file from one client or the other. NFS block-based writes may interleave, producing a mixed file.

**Scalability**: AFSv2 supported ~50 clients/server (vs. ~20 in AFSv1). After first access establishes callback, subsequent accesses entirely local.

**AFS crash recovery**:
- **Client crash**: On rejoin, treat all cache as suspect; revalidate with TestAuth before use
- **Server crash**: Callbacks lost (in-memory only); server broadcasts "invalidate cache" on restart; clients must revalidate all cached files

**AFS vs. NFS performance** (qualitative):

| Workload | Better System | Reason |
|----------|--------------|--------|
| Small file re-read | Equal | Both cache in memory |
| Large file re-read | AFS | AFS has local disk cache; NFS must re-fetch over network |
| Sequential write (new file) | Equal | Both buffer locally, flush on close |
| Sequential overwrite | NFS | AFS fetches old file first (wasted); NFS just overwrites blocks |
| Single read/write in large file | NFS | AFS fetches entire file; NFS proportional I/O |

**AFS additional features**:
- Global namespace (all clients see same file names)
- Strong security (authentication + private files)
- Flexible user-managed ACLs
- Simplified server administration tools

---

## Key Formulas and Quantitative Reference

---

### Scheduling

| Formula | Variables |
|---------|---------|
| Turnaround = T_completion − T_arrival | Performance |
| Response = T_firstrun − T_arrival | Interactivity |
| CFS quantum = sched_latency / n | n = runnable processes |
| Nice weight ratio ≈ 1.25× per nice level | ~10% throughput per level |

### Disk I/O

| Formula | Variables |
|---------|---------|
| T_I/O = T_seek + T_rotation + T_transfer | Disk access time |
| Rotation latency avg = 0.5 / (RPM/60) | At 7200 RPM = 4.17ms |

### Bandwidth Amortization (FFS, LFS, SSD)

```
D = (F / (1 − F)) × Rpeak × Tposition
```

| Parameter | Meaning |
|-----------|---------|
| D | Required buffer size |
| F | Target fraction of peak bandwidth |
| Rpeak | Peak sequential bandwidth |
| Tposition | Positioning time (seek + rotation) |

### File System I/O Counts (vsfs)

| Operation | I/O count | Breakdown |
|-----------|----------|-----------|
| Read one block | 2 | Read inode + read data block |
| Write one block | 5 | Read bitmap, write bitmap, read inode, write inode, write data |
| Create file | 10+ | Inode bitmap R+W, inode W, dir data R+W, dir inode W |

### Flash SSD

| Value | Calculation |
|-------|------------|
| Page mapping table (1TB, 4KB pages) | 256M entries × 4 bytes = 1GB RAM |
| NAND cell types | SLC: 100K P/E; MLC: 10K P/E; TLC: 4.5K P/E |

### RAID Capacity and Reliability

| Level | Usable capacity | Disk failures tolerated |
|-------|----------------|------------------------|
| RAID-0 | N | 0 |
| RAID-1 | N/2 | 1 per mirror pair |
| RAID-4/5 | N−1 | 1 |
| RAID-6/DP | N−2 | 2 |

---

## Terminology Reference

---

| Term | Definition |
|------|-----------|
| **Address space** | OS abstraction giving each process private memory view |
| **ASID** | Address Space ID; tags TLB entries to avoid flush on context switch |
| **Atomicity** | Operation completes entirely or not at all; no partial results visible |
| **Backpointer (BBC)** | Each block stores pointer back to its owner; detects inconsistency lazily |
| **Base and bounds** | Simple relocation: PA = VA + base; check VA < bounds |
| **Belady's anomaly** | FIFO: adding more frames can increase miss rate |
| **Block group** | FFS/ext: consecutive disk region containing superblock copy, bitmaps, inodes, data |
| **Callback (AFS)** | Server promise to notify client when cached file changes; breaks on update |
| **CAS** | Compare-and-swap: atomic `if (*ptr == expected) { *ptr = new; return true; }` |
| **Checkpoint region** | LFS fixed-location pointer to current imap; updated ~30s |
| **Chunk size** | RAID/LFS stripe unit; tradeoff between parallelism and locality |
| **Clock algorithm** | Approximation of LRU using reference bit; circular sweep |
| **Condition variable** | Synchronization primitive for waiting on condition; used with mutex |
| **Context switch** | OS saves current thread state, restores another thread's state |
| **Copy-on-write (COW)** | Never overwrite; write new version; atomically update root pointer |
| **CR** | Checkpoint region (LFS) |
| **CRC** | Cyclic redundancy check; binary polynomial modulo operation |
| **Critical section** | Code region requiring mutual exclusion |
| **Cylinder group** | FFS: N consecutive disk cylinders treated as placement unit |
| **Data journaling** | Journal both metadata and user data |
| **Deadlock** | Circular wait among threads; all blocked permanently |
| **Direct execution** | Run process directly on CPU (no simulation/interpretation) |
| **Dirty bit** | PTE bit indicating page modified since last written to disk |
| **DSM** | Distributed Shared Memory; failed approach to distributed computing |
| **ECC** | Error-Correcting Code; in-disk mechanism to detect/correct errors |
| **Erase block** | Flash unit of erasure (128KB–2MB); must be erased before reprogramming |
| **Event loop** | Single-threaded asynchronous I/O model using select/poll/epoll |
| **Extent** | Contiguous file storage descriptor: (start block, length) |
| **External fragmentation** | Unusable free space in gaps between variable-size allocations |
| **FID (AFS)** | File Identifier: volume ID + file ID + uniquifier |
| **File descriptor** | Per-process integer indexing into open file table |
| **File handle (NFS)** | volume ID + inode number + generation number |
| **Fletcher checksum** | Two-byte rolling checksum; nearly as strong as CRC |
| **Fork** | Create new process as copy of caller |
| **Frame** | Physical memory page-sized slot |
| **fsck** | File system check; O(disk size) consistency repair tool |
| **FTL** | Flash Translation Layer; presents block interface to flash hardware |
| **Futex** | Fast userspace mutex; user-space CAS + kernel sleep on contention |
| **GC (garbage collection)** | LFS/FTL: reclaim space occupied by dead (old version) blocks |
| **Generation number** | Counter incremented when inode recycled; prevents stale FH reuse |
| **Hard link** | Directory entry pointing to existing inode; increments link count |
| **High watermark / Low watermark** | Swap daemon triggers: start evicting at LW, stop at HW |
| **Hybrid mapping (FTL)** | Log table (per-page) for recent writes + data table (per-block) for stable data |
| **Imap** | LFS inode map: maps inode number to current disk address |
| **Inode** | On-disk data structure storing file metadata and block pointers |
| **Inverted page table** | One entry per physical frame; indexed by frame not VPN |
| **Journaling** | Write-ahead logging for crash consistency |
| **Kernel mode** | CPU privilege mode with full hardware access |
| **LFU** | Least Frequently Used page replacement |
| **Link count** | Inode field; number of directory entries pointing to this inode |
| **Lock** | Mutual exclusion primitive; held by at most one thread |
| **LRU** | Least Recently Used; near-optimal page replacement with locality |
| **LSE** | Latent Sector Error; detectable disk error (ECC fails for that sector) |
| **LFS** | Log-Structured File System; write sequentially, never overwrite |
| **Marshaling** | Packing RPC arguments into byte buffer for transmission |
| **Metadata journaling** | Journal only metadata (not user data); common mode |
| **MMU** | Memory Management Unit; hardware performing address translation |
| **MLFQ** | Multi-Level Feedback Queue; adaptive scheduler |
| **Mount** | Attach file system to directory tree at mount point |
| **MQMS** | Multi-Queue Multiprocessor Scheduling; one queue per CPU |
| **Mutex** | Binary lock (mutual exclusion); semaphore initialized to 1 |
| **NCQ** | Native Command Queuing; disk reorders I/O queue internally |
| **Ordered mode** | Metadata journaling variant; data written to final location before journaling metadata |
| **Overprovisioning (SSD)** | Extra raw flash capacity to reduce GC frequency and write amplification |
| **P/E cycle** | Program/Erase cycle; unit of flash wear |
| **Page** | Fixed-size unit of virtual and physical memory (typically 4KB) |
| **Page fault** | Access to non-present page; triggers OS handler to fetch from disk |
| **Page table** | Per-process array: VPN → PTE (PFN + bits) |
| **Parity** | XOR of data blocks; allows reconstruction of one failed block |
| **PCB** | Process Control Block; OS data structure tracking process state |
| **PFN** | Physical Frame Number |
| **Process** | OS abstraction of running program; address space + registers + open files |
| **PTE** | Page Table Entry; contains PFN + valid/present/dirty/protection bits |
| **Race condition** | Bug where outcome depends on thread scheduling order |
| **RAID** | Redundant Array of Inexpensive Disks |
| **RCU** | Read-Copy-Update; synchronization for read-mostly data structures |
| **Redo logging** | On recovery, replay all committed transactions |
| **Reference bit** | PTE bit set by hardware on page access; used by clock algorithm |
| **Revoke record** | Journal entry indicating a block should not be replayed during recovery |
| **Round Robin (RR)** | Time-slice scheduler; rotates through runnable processes |
| **RPC** | Remote Procedure Call; makes remote calls look local |
| **Scrubbing** | Periodic background disk read to verify all checksums |
| **Segment (LFS)** | Large contiguous write unit buffered in memory then flushed to disk |
| **Segmentation** | Memory management with multiple variable-size regions |
| **Semaphore** | Integer synchronization primitive; P (wait/decrement), V (signal/increment) |
| **Sequence number** | Detects duplicate packets/messages in reliable communication |
| **Silent corruption** | Data error undetectable by disk's own ECC |
| **SJF** | Shortest Job First; optimal turnaround if all jobs arrive simultaneously |
| **SLC/MLC/TLC** | Single/Multi/Triple Level Cell NAND flash |
| **SQMS** | Single Queue Multiprocessor Scheduling |
| **SRTF/STCF** | Shortest Remaining/Time-to-Completion First; preemptive SJF |
| **Stack algorithm** | Page replacement: adding frames never increases misses (LRU, OPT) |
| **Stateless protocol (NFS)** | Server holds no client state; each request self-contained |
| **Sub-blocks (FFS)** | 512-byte allocatable units for small files |
| **Superblock** | FS metadata block: size, inode count, data count, magic number |
| **Swap space** | Disk area for evicted pages |
| **Symbolic link** | Special file type storing target pathname text |
| **Test-and-set** | Atomic instruction: read old value, write new value |
| **Thread** | Unit of execution; shares address space, has private stack/registers/PC |
| **Thrashing** | Working set > RAM → system spends more time paging than computing |
| **Ticket lock** | Fetch-and-add–based lock; ensures FIFO ordering |
| **TLB** | Translation Lookaside Buffer; hardware cache of VPN→PFN mappings |
| **TOCTTOU** | Time of Check to Time of Use; race between validation and use |
| **TxB / TxE** | Transaction Begin / Transaction End markers in journal |
| **UDP** | Unreliable Datagram Protocol |
| **Unified page cache** | VM pages and FS pages in single cache; avoids double buffering |
| **User mode** | CPU privilege mode with restricted instruction access |
| **VFS/Vnode** | Virtual File System; pluggable FS interface in kernel |
| **VPN** | Virtual Page Number |
| **vruntime** | CFS virtual runtime; accumulates at rate 1/weight |
| **Wear leveling** | Distributing writes evenly across all flash blocks |
| **Work stealing** | Multicore scheduling: underloaded CPU pulls jobs from overloaded CPU |
| **Working set** | Set of pages a process actively uses |
| **Write amplification** | Extra writes beyond logically required (FTL GC, RAID small write) |
| **Write buffering** | Delay writes in memory; batch and schedule; risk: data loss on crash |
| **XDR** | eXternal Data Representation; canonical byte-order format in Sun RPC |
| **Zombie** | Process that exited but not yet reaped by parent |

---

## Tradeoff Analysis

---

### Scheduling Policy Tradeoffs

| Axis | SJF/STCF | Round Robin | MLFQ | CFS |
|------|----------|------------|------|-----|
| Turnaround | Optimal | Poor | Good | Good |
| Response | Poor | Optimal | Good | Good |
| Fairness | Poor | Perfect | Good | Good |
| Requires job length | Yes | No | No (learned) | No |
| Starvation risk | Yes (long jobs) | No | Yes (without boost) | No |

### Memory Management Tradeoffs

| Mechanism | Fragmentation | Overhead | Flexibility |
|-----------|--------------|---------|------------|
| Base and bounds | External | Minimal | None (single region) |
| Segmentation | External | Low | Good (code/heap/stack) |
| Paging | Internal (partial page) | TLB + page table memory | Full |
| Multi-level paging | Internal | Lower memory, more TLB miss cost | Full |

### File System Consistency Tradeoffs

| Approach | Recovery time | Write overhead | Complexity |
|----------|--------------|---------------|-----------|
| fsck only | O(disk size) | None | Low |
| Data journaling | O(log size) | 2× writes (log + checkpoint) | Medium |
| Metadata journaling | O(log size) | 1.x× writes | Medium |
| Soft updates | Near-zero | Write reordering cost | Very high |
| COW (ZFS/btrfs) | Near-zero | Space overhead (old versions) | Medium |

### NFS vs. AFS Tradeoffs

| Property | NFS | AFS |
|----------|-----|-----|
| Caching granularity | Block (memory) | Whole file (disk) |
| Server state | Stateless | Callback state (in memory) |
| Crash recovery | Trivial (retry) | Complex (invalidate all caches) |
| Scalability | ~20 clients/server | ~50 clients/server |
| Small random I/O | Good (proportional) | Poor (fetches whole file) |
| Large sequential re-read | Poor (re-fetch over net) | Good (local disk cache) |
| Consistency model | Close-to-open + attribute cache TTL | Callback-based; flush-on-close |
| Concurrent writers | Block-level mixing possible | Last-writer-wins (whole file) |

### SSD vs. HDD Tradeoffs

| Property | SSD | HDD |
|----------|-----|-----|
| Random read | 222–287 MB/s | ~2 MB/s |
| Random write | 39–103 MB/s | ~2 MB/s |
| Sequential | Comparable | ~200 MB/s |
| Cost/GB | ~$0.60 | ~$0.05 |
| Wear | Yes (P/E cycles) | No |
| Seek/rotation | None | 5–20ms |
| Write amplification | Yes (GC) | No |

---

## Process Architecture Diagrams

---

### Address Space Layout

```
0x00000000  ┌─────────────┐
            │    Code     │  (text segment, read-only)
            ├─────────────┤
            │    Data     │  (initialized globals)
            ├─────────────┤
            │    Heap     │  grows ↓ (malloc/free)
            │     ↓       │
            │    ...      │
            │     ↑       │
            │   Stack     │  grows ↑ (function calls, locals)
0xFFFFFFFF  └─────────────┘
```

### Two-Level Page Table

```
Virtual Address: [ VPN1 (10) | VPN2 (10) | offset (12) ]
                      │              │
                      ▼              │
              Page Directory         │
              [PDE → page of PTEs]   │
                      │              ▼
                      └──→ Page Table Page
                           [PTE → PFN]
                                 │
                                 ▼
                         Physical Page + offset
```

### LFS On-Disk Structure

```
Disk:
┌────┬────┬────┬─────────────────┬────────────────┐
│ CR │    │    │   Segment N     │   Segment N+1  │
│    │ .. │ .. │ data|inode|imap │ data|inode|imap│
└────┴────┴────┴─────────────────┴────────────────┘
  ↑ fixed location
  points to current imap chunks
```

### Journal (Circular Log)

```
Journal on disk:
┌─────┬───────────────────────────────┬───────────┐
│ JS  │  TxB | I[v2] | B[v2] | Db | TxE │  free  │
└─────┴───────────────────────────────┴───────────┘
  JS = Journal Superblock (oldest/newest tx pointers)
```

### RAID-5 Layout (5 disks, stripe width 4)

```
Stripe  D0   D1   D2   D3   D4
  0      0    1    2    3    P
  1      4    5    6    P    7
  2      8    9    P   10   11
  3     12    P   13   14   15
  4      P   16   17   18   19
```

P rotates across all disks; eliminates single parity disk bottleneck.

---

## Key Design Principles

---

| Principle | Description | Example |
|-----------|-------------|---------|
| **Abstraction** | Hide complexity behind a clean interface | Process (hides CPU scheduling), address space (hides physical memory), file (hides disk geometry) |
| **Virtualization** | Make one physical resource appear as many (or more capable) virtual resources | CPU virtualization, memory virtualization |
| **Separation of policy and mechanism** | Low-level how (mechanism) separate from high-level which (policy) | Scheduler (policy) uses timer interrupt (mechanism) |
| **Locality** | Programs tend to reuse the same memory/data recently accessed | TLBs, caches, LRU replacement |
| **Amortization** | Spread fixed costs over many operations | Larger I/O requests amortize seek costs; larger time slices amortize context-switch cost |
| **Overlap / Concurrency** | Do multiple things at once | Overlap disk I/O with CPU computation; DMA with CPU processing |
| **Redundancy** | Keep extra copies to survive failures | RAID-1 (mirroring), RAID-5 (parity), journaling |
| **Write-ahead logging** | Record intended change before making it | File system journaling; database write-ahead log |
| **Learn from history** | Use the past to predict the future | MLFQ, LRU, branch predictors, hardware prefetchers |
| **Transparency** | New functionality added without requiring changes to existing users | RAID appears as a single disk; virtual memory appears as private memory |

---

## Anti-Patterns and Common Mistakes

---

| Anti-Pattern | Why It's Wrong | Correct Approach |
|-------------|---------------|-----------------|
| **Spin-waiting without a lock** | Wastes CPU cycles; race condition if condition changes between check and sleep | Use condition variable with a mutex |
| **Using `if` instead of `while` on condition wait** | Spurious wakeups and multiple waiters can cause incorrect re-entry | Always use `while (condition_not_met)` around wait() |
| **Signaling without holding a lock** | Introduces a race between the waiter checking the condition and calling wait | Always hold the mutex when calling signal/broadcast |
| **Single condition variable in producer-consumer** | Producer may wake another producer (not a consumer), leading to incorrect behavior | Use separate condition variables for "empty" and "full" |
| **Acquiring locks in different orders in different threads** | Causes deadlock | Enforce a global total lock-ordering convention |
| **Holding a lock during a long operation** | Causes poor performance; other threads starve | Hold locks only for the minimum critical section |
| **FIFO scheduling with variable job lengths** | Convoy effect: short jobs stuck behind a long one | Use SJF/STCF or MLFQ |
| **Journaling data and metadata without writing data first (ordered journaling)** | After crash, committed inode points to garbage data | Write data blocks before committing metadata to journal |
| **Issuing all journal writes at once** | Disk may reorder writes; TxE may arrive before all data, creating false commit | Write data + metadata first; only then write TxE atomically |
| **Page replacement with FIFO on sequential workloads** | 0% hit rate for looping-sequential access patterns; Belady's Anomaly possible | Use LRU approximation (Clock) or Random for such workloads |
| **Disabling interrupts as a general-purpose lock** | Doesn't work on multiprocessors; can lose interrupts; requires trusting all user code | Use hardware atomic instructions (test-and-set, CAS) |
| **Using lock-free structures with mutable shared state without CAS** | Race conditions on update | Use compare-and-swap (CAS) for lock-free updates |
