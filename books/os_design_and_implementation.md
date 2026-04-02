# Operating Systems: Design and Implementation — Reference

*Andrew S. Tanenbaum & Albert S. Woodhull, 3rd Edition (2006)*

---

## 1. Introduction

### 1.1 The Two Views of an Operating System

| View | Perspective | Description |
|------|------------|-------------|
| **Extended Machine** (Virtual Machine) | Top-down | The OS hides the ugly hardware details (e.g., disk controller registers, interrupt handling, timers, memory management) and presents the programmer with a nice, simple abstraction. Example: instead of dealing with the NEC PD765 floppy disk controller's 16 commands, 13 parameters packed in 9 bytes, and 23 status/error fields packed in 7 bytes, the programmer sees "read block from file." The OS provides a variety of services via **system calls**. |
| **Resource Manager** | Bottom-up | The OS manages all pieces of a complex system -- processors, memories, timers, disks, network interfaces, printers -- providing orderly and controlled allocation among competing programs. It keeps track of who is using which resource, grants resource requests, accounts for usage, and mediates conflicting requests. |

#### Resource Multiplexing

| Type | Mechanism | Example |
|------|-----------|---------| 
| **Time multiplexing** | Different programs/users take turns using a resource | CPU scheduling: OS allocates CPU to one program, then another; printer queue ordering |
| **Space multiplexing** | Each program gets part of the resource simultaneously | Main memory divided among several running programs; disk holds files from many users |

### 1.2 History of Operating Systems

| Generation | Era | Technology | OS Characteristics | Key Systems/Events |
|-----------|-----|-----------|-------------------|-------------------|
| **0 (Pre-history)** | Pre-1945 | Mechanical | No operating system. Charles Babbage's analytical engine (never completed). Ada Lovelace hired as first programmer. | Analytical engine |
| **1st Generation** | 1945--1955 | Vacuum tubes, plugboards | No operating system. Single group designed, built, programmed, operated each machine. Programming in absolute machine language via plugboards (later punched cards). One job at a time; programmer signed up for time slots. Problems were straightforward numerical calculations. | Howard Aiken (Harvard), von Neumann (IAS Princeton), Eckert & Mauchley (UPenn), Konrad Zuse (Germany) |
| **2nd Generation** | 1955--1965 | Transistors | **Batch systems**. Clear separation of designers, builders, operators, programmers, maintenance. Mainframes locked in air-conditioned rooms. Jobs submitted on card decks; collected into batches on magnetic tape; run sequentially. Job control cards ($JOB, $FORTRAN, $LOAD, $RUN, $END). | IBM 1401 (card reading), IBM 7094 (computing). OS examples: FMS (Fortran Monitor System), IBSYS |
| **3rd Generation** | 1965--1980 | Integrated Circuits (ICs) | **Multiprogramming**: memory partitioned, multiple jobs resident; CPU kept busy while one job waits for I/O. **Spooling** (Simultaneous Peripheral Operation On Line): jobs read from cards to disk. **Timesharing**: each user has an online terminal; fast interactive service. | IBM System/360 family, OS/360. CTSS (first serious timesharing, MIT). **MULTICS** (MIT, Bell Labs, GE) -- "computer utility." **UNIX** (Ken Thompson, Bell Labs, PDP-7). POSIX standard. Minicomputers (DEC PDP-1, PDP-11). |
| **4th Generation** | 1980--present | LSI / microprocessors | **Personal computers**. GUIs (invented by Doug Engelbart at SRI). Network operating systems and distributed operating systems. | Intel 8080 + CP/M. Apple II + 6502. IBM PC + MS-DOS. Apple Macintosh (1984) with GUI. Windows (from Windows NT onward, full 32-bit). Linux (Linus Torvalds, 1991; 1.0 released March 13, 1994). X Window System (MIT). |

#### Key 3rd Generation Concepts

| Concept | Definition |
|---------|-----------|
| **Multiprogramming** | Partitioning memory into several pieces with a different job in each partition; while one job waits for I/O, another uses the CPU |
| **Spooling** | Simultaneous Peripheral Operation On Line -- reading jobs from cards onto disk; loading new jobs from disk as running jobs finish |
| **Timesharing** | Variant of multiprogramming where each user has an online terminal; CPU allocated in turn to jobs that want service; provides fast, interactive response |

#### UNIX Lineage

- Ken Thompson (Bell Labs) wrote stripped-down one-user MULTICS on PDP-7 --> became **UNIX**
- Two major versions: **System V** (AT&T) and **BSD** (Berkeley)
- BSD variants: FreeBSD, OpenBSD, NetBSD
- **POSIX** (IEEE): standard defining minimal system call interface for conformant UNIX systems

### 1.3 Core OS Concepts

#### Processes

| Property | Description |
|----------|-------------|
| **Definition** | A program in execution |
| **Address space** | List of memory locations (min to max) the process can read and write; contains executable program, data, and stack |
| **Registers** | Program counter, stack pointer, other hardware registers |
| **Process table** | OS table (array or linked list of structures), one entry per process, storing all info about each process other than its address space |
| **Core image** | The address space of a (suspended) process (named after magnetic core memories) |
| **Child processes** | A process can create one or more child processes, forming a **process tree** |
| **Interprocess communication** | Related cooperating processes communicate and synchronize their activities |
| **UID** | User IDentification -- every process has the UID of the person who started it; child inherits parent's UID |
| **GID** | Group IDentification -- users can be members of groups |
| **Superuser** | Special UID with power to violate many protection rules |
| **Signals** | Software analog of hardware interrupts; caused by timers, hardware traps (illegal instruction, invalid address), or user action (CTRL-C) |

##### Process Memory Layout

```
Address (hex)
FFFF  +------------------+
      |      Stack       |  (grows downward)
      +------------------+
      |       Gap        |
      +------------------+
      |      Data        |  (grows upward via brk)
      +------------------+
0000  |      Text         |
      +------------------+
```

#### Files

| Property | Description |
|----------|-------------|
| **Directory** | Way of grouping files together; entries may be files or other directories, forming a hierarchy (tree) |
| **Root directory** | Top of the directory hierarchy |
| **Absolute path name** | Path from root directory, with slashes separating components (e.g., `/Faculty/Prof.Brown/Courses/CS101`) |
| **Relative path name** | Path relative to current working directory |
| **Working directory** | Current directory for a process; relative paths resolved from here; changed via system call |
| **Protection code** | 11-bit binary: 3 fields of 3 rwx bits (owner, group, others) + 2 bits (SETUID, SETGID). Example: `rwxr-x--x` |
| **File descriptor** | Small integer returned when file is opened; used in subsequent operations. Error = -1. |
| **Mounted file system** | File system on removable media attached to main tree via `mount` call |
| **Special files** | Make I/O devices look like files; kept in `/dev`. **Block special files**: model randomly addressable block devices (disks). **Character special files**: model character-stream devices (printers, modems). |
| **Pipe** | Pseudofile connecting two processes; one writes, the other reads; communication looks like ordinary file I/O |
| **i-number** | Unique number identifying each file; index into table of **i-nodes** |
| **i-node** | Structure telling who owns a file, where its disk blocks are, etc. |
| **Directory entry** | Pair of (i-number, ASCII name) |

#### The Shell

| Property | Description |
|----------|-------------|
| **Definition** | The command interpreter; not part of the OS, but makes heavy use of OS features |
| **Variants** | sh (original), csh, ksh, zsh, bash |
| **Standard input/output** | Terminal by default |
| **Prompt** | Character (e.g., `$`) indicating shell is waiting for a command |
| **Operation** | Shell creates child process to run command; waits for child to terminate; prints prompt again |
| **Output redirection** | `date >file` -- redirect stdout to file |
| **Input redirection** | `sort <file1 >file2` -- stdin from file1, stdout to file2 |
| **Pipes** | `cat file1 file2 file3 \| sort >/dev/lp` -- connect stdout of one program to stdin of another |
| **Background jobs** | Append `&` -- shell does not wait for completion; gives prompt immediately |

### 1.4 System Calls -- Complete Catalog (53 main calls, per Fig. 1-9)

#### Process Management

| Call | Signature | Description |
|------|-----------|-------------|
| `fork` | `pid = fork()` | Create a child process identical to the parent. Returns 0 in child, child's PID in parent. Only way to create a new process in MINIX 3. |
| `waitpid` | `pid = waitpid(pid, &statloc, opts)` | Wait for a child to terminate. Can wait for specific child or any child (pid = -1). Sets statloc to child's exit status. Replaces older `wait`. |
| `wait` | `s = wait(&status)` | Old version of waitpid (obsolete, kept for backward compatibility) |
| `execve` | `s = execve(name, argv, envp)` | Replace a process' core image with the named file. Parameters: file name, argument array pointer, environment array pointer. Most complex POSIX system call. Library variants: execl, execv, execle. |
| `exit` | `exit(status)` | Terminate process execution and return status (0--255). Low byte of statloc = termination status; high byte = exit value. |
| `brk` | `size = brk(addr)` | Set the size of the data segment. addr = new end address. Not POSIX standard. Library routine `sbrk` adds/subtracts bytes. |
| `getpid` | `pid = getpid()` | Return the caller's process ID |
| `getpgrp` | `pid = getpgrp()` | Return the ID of the caller's process group |
| `setsid` | `pid = setsid()` | Create a new session and return its process group ID |
| `ptrace` | `l = ptrace(req, pid, addr, data)` | Used for debugging; allows debugger to read/write controlled process' memory and manage it |

#### Signaling

| Call | Signature | Description |
|------|-----------|-------------|
| `sigaction` | `s = sigaction(sig, &act, &oldact)` | Define action to take on signals. Provides address of signal handling procedure and place to store current one. Replaces older `signal` call. |
| `sigreturn` | `s = sigreturn(&context)` | Return from a signal handler; restores process state to what it was before the signal |
| `sigprocmask` | `s = sigprocmask(how, &set, &old)` | Examine or change the signal mask (bitmap of blocked signals) |
| `sigpending` | `s = sigpending(set)` | Get the set of blocked (pending) signals as a bitmap |
| `sigsuspend` | `s = sigsuspend(sigmask)` | Atomically replace the signal mask and suspend the process |
| `kill` | `s = kill(pid, sig)` | Send a signal to a process. Processes must share same UID. Signal 9 (SIGKILL) cannot be caught or ignored. |
| `alarm` | `residual = alarm(seconds)` | Set the alarm clock; after specified seconds, SIGALRM is sent. Only one alarm outstanding at a time. Parameter of 0 cancels pending alarm. |
| `pause` | `s = pause()` | Suspend the caller until the next signal |

##### Key Signals Discussed

| Signal | Trigger | Default Action |
|--------|---------|---------------|
| SIGINT | CTRL-C | Kill the process |
| SIGQUIT | CTRL-\\ | Kill the process + core dump |
| SIGKILL (9) | `kill` system call | Kill the process (cannot be caught or ignored) |
| SIGALRM | `alarm` timer expiration | Kill the process |

##### Signal Constants

| Constant | Meaning |
|----------|---------|
| `SIG_IGN` | Ignore all subsequent signals of specified type |
| `SIG_DFL` | Restore default action for signal |

#### File Management

| Call | Signature | Description |
|------|-----------|-------------|
| `creat` | `fd = creat(name, mode)` | Obsolete way to create a new file. Creates and opens for writing. If file exists, truncates to length 0. Mode specifies rwx bits (octal). Now superseded by `open`. |
| `mknod` | `fd = mknod(name, mode, addr)` | Create a regular, special, or directory i-node. Third param: major device (high byte) + minor device (low byte). Superuser only. |
| `open` | `fd = open(file, how, ...)` | Open a file for reading, writing, or both. `how`: O_RDONLY, O_WRONLY, O_RDWR. Can also create new files. |
| `close` | `s = close(fd)` | Close an open file; makes file descriptor available for reuse |
| `read` | `n = read(fd, buffer, nbytes)` | Read data from a file into a buffer. Returns bytes actually read (may be < nbytes at EOF). -1 on error (errno set). |
| `write` | `n = write(fd, buffer, nbytes)` | Write data from a buffer into a file |
| `lseek` | `pos = lseek(fd, offset, whence)` | Move the file pointer. `whence`: relative to beginning, current position, or end of file. Returns absolute position. |
| `stat` | `s = stat(name, &buf)` | Get a file's status information (by name). Returns struct with dev, ino, mode, nlink, uid, gid, rdev, size, atime, mtime, ctime. |
| `fstat` | `s = fstat(fd, &buf)` | Get a file's status information (by file descriptor). Same struct as stat. |
| `dup` | `fd = dup(fd)` | Allocate a new file descriptor for an open file. Always returns lowest available fd. Variant: `dup2(fd, fd2)` assigns specific fd. |
| `pipe` | `s = pipe(&fd[0])` | Create a pipe. Returns two file descriptors: fd[0] for reading, fd[1] for writing. |
| `ioctl` | `s = ioctl(fd, request, argp)` | Perform special operations on a file. Main use: terminal control. Three terminal modes: **cooked** (canonical -- normal editing, signals), **raw** (all processing disabled, partial lines returned), **cbreak** (editing disabled but signals enabled). POSIX: canonical vs. noncanonical mode. |
| `access` | `s = access(name, amode)` | Check a file's accessibility for the real UID. Mode: 4=read, 2=write, 1=execute, 0=exists. |
| `rename` | `s = rename(old, new)` | Give a file a new name |
| `fcntl` | `s = fcntl(fd, cmd, ...)` | File locking and other operations. Supports advisory file locking (lock/unlock parts of files). |

##### stat Structure

| Field | Type | Description |
|-------|------|-------------|
| `st_dev` | short | Device where i-node belongs |
| `st_ino` | unsigned short | I-node number |
| `st_mode` | unsigned short | Mode word |
| `st_nlink` | short | Number of links |
| `st_uid` | short | User ID |
| `st_gid` | short | Group ID |
| `st_rdev` | short | Major/minor device for special files |
| `st_size` | long | File size |
| `st_atime` | long | Time of last access |
| `st_mtime` | long | Time of last modification |
| `st_ctime` | long | Time of last change to i-node |

#### Directory and File System Management

| Call | Signature | Description |
|------|-----------|-------------|
| `mkdir` | `s = mkdir(name, mode)` | Create a new directory |
| `rmdir` | `s = rmdir(name)` | Remove an empty directory |
| `link` | `s = link(name1, name2)` | Create a new directory entry (name2) pointing to the same i-node as name1. Both names refer to the same file. |
| `unlink` | `s = unlink(name)` | Remove a directory entry. If no entries remain pointing to the file's i-node, the file is removed from disk. |
| `mount` | `s = mount(special, name, flag)` | Mount a file system. `special`: block special file (e.g., `/dev/cdrom0`). `name`: mount point (e.g., `/mnt`). `flag`: read-write or read-only. |
| `umount` | `s = umount(special)` | Unmount a file system |
| `sync` | `s = sync()` | Flush all cached blocks to the disk. Program `update` runs sync every 30 seconds in background. |
| `chdir` | `s = chdir(dirname)` | Change the working directory |
| `chroot` | `s = chroot(dirname)` | Change the root directory. All absolute paths start at new root. Superuser only. Used for security (FTP, HTTP servers). |

#### Protection

| Call | Signature | Description |
|------|-----------|-------------|
| `chmod` | `s = chmod(name, mode)` | Change a file's protection bits. 9 rwx bits + SETUID (04000) + SETGID (02000). |
| `getuid` | `uid = getuid()` | Get the caller's UID (library provides getuid for real, geteuid for effective) |
| `getgid` | `gid = getgid()` | Get the caller's GID (library provides getgid for real, getegid for effective) |
| `setuid` | `s = setuid(uid)` | Set the caller's UID (both real and effective). Superuser only. |
| `setgid` | `s = setgid(gid)` | Set the caller's GID (both real and effective). Superuser only. |
| `chown` | `s = chown(name, owner, group)` | Change a file's owner and group. Superuser only. |
| `umask` | `oldmask = umask(complmode)` | Set internal bit mask used to mask off mode bits when a file is created. Inherited by child processes. Example: `umask(022)` causes `creat("file", 0777)` to set mode 0755. |

##### SETUID / SETGID Mechanism

- When a user executes a program with SETUID bit on, the process' **effective UID** becomes the file owner's UID for the duration of execution
- Allows ordinary users to execute privileged operations in controlled ways (e.g., `mkdir` program owned by superuser with mode 04755)
- **Real UID/GID** vs. **Effective UID/GID**: four library routines to extract -- `getuid`, `getgid`, `geteuid`, `getegid`

#### Time Management

| Call | Signature | Description |
|------|-----------|-------------|
| `time` | `seconds = time(&seconds)` | Get the elapsed time since Jan. 1, 1970 (midnight, start of day), in seconds |
| `stime` | `s = stime(tp)` | Set the elapsed time since Jan. 1, 1970. Superuser only. |
| `utime` | `s = utime(file, timep)` | Set a file's "last access" time. Owner or superuser only. Used by `touch`. |
| `times` | `s = times(buffer)` | Get the user and system CPU times used so far, plus total user and system times of all children combined |

### 1.5 OS Structure Models -- Comparison

| Model | How It Works | Advantages | Disadvantages | Key Example |
|-------|-------------|-----------|--------------|-------------|
| **Monolithic** | "The Big Mess." All procedures compiled and linked into single object file. Any procedure can call any other. Basic structure: (1) main program dispatching to service procedures, (2) service procedures handling system calls, (3) utility procedures. User mode to kernel mode via trap/supervisor call instruction. | Simple to implement; fast (no message passing overhead) | No information hiding; no structure; hard to maintain; a bug anywhere can crash everything | Traditional UNIX, Linux, most common OS structure |
| **Layered** | OS organized as hierarchy of layers, each built upon the one below. Each layer provides abstraction to layer above. | Clean separation of concerns; each layer can be debugged independently | Performance overhead from layer crossings; difficulty in correctly defining layers | **THE system** (Dijkstra, 1968): 6 layers (0: CPU multiprogramming, 1: memory management, 2: operator-process communication, 3: I/O management, 4: user programs, 5: operator). **MULTICS** rings (concentric, inner = more privileged, enforced by hardware). |
| **Virtual Machines** | Virtual machine monitor runs on bare hardware, provides multiple exact copies of the bare hardware (including kernel/user mode, I/O, interrupts). Each VM can run its own OS. Separates multiprogramming from extended machine function. | Complete isolation between VMs; each can run different OS; simpler components; flexible | Complexity of simulating bare hardware efficiently; overhead | **VM/370** (IBM): VMs run CMS or OS/360 descendants. Pentium virtual 8086 mode. VMWare, Microsoft Virtual PC. **JVM** (Java Virtual Machine). |
| **Exokernel** | Kernel-mode program allocates resources to user-level VMs and checks that no VM uses another's resources. Each VM gets subset of actual physical resources (e.g., specific disk blocks). | Saves a layer of address remapping (no disk block translation needed); separates multiprogramming from user OS code with less overhead | Each VM restricted to allocated resources | MIT exokernel (Engler et al., 1995) |
| **Client-Server** (Microkernel) | Most OS functions implemented as user-mode server processes. Client sends request message to server; server does work and sends reply. Kernel handles only message passing between clients and servers. | Bugs in servers don't crash whole machine; adaptable to distributed systems (messages can cross network transparently); each server is small and manageable | Performance overhead from message passing; some functions hard to do in user space (I/O device registers) | **MINIX 3**: drivers in user space, use kernel calls for I/O register access. Split between **mechanism** (kernel) and **policy** (user-space servers). |

#### THE System Layer Diagram

```
+--------------------------------------------------+
| Layer 5: The operator                             |
+--------------------------------------------------+
| Layer 4: User programs                            |
+--------------------------------------------------+
| Layer 3: Input/output management                  |
+--------------------------------------------------+
| Layer 2: Operator-process communication           |
+--------------------------------------------------+
| Layer 1: Memory and drum management               |
+--------------------------------------------------+
| Layer 0: Processor allocation & multiprogramming  |
+--------------------------------------------------+
```

#### Client-Server Model Diagram

```
User mode:  [Client] [Client] [ProcServer] [TermServer] [FileServer] [MemServer]
              |         |          ^             ^            ^            ^
              |         |          |             |            |            |
              +------>--+-----messages---------->+----------->+----------->+
                                   |
Kernel mode:           [ Microkernel -- handles message passing ]
```

#### Monolithic System Call Mechanism (11 steps for `read(fd, buffer, nbytes)`)

```
Step  1-3: User program pushes nbytes, &buffer, fd onto stack (reverse order)
Step  4:   Call to library procedure `read` (normal procedure call)
Step  5:   Library puts system call number in register
Step  6:   TRAP instruction: user mode --> kernel mode, jump to fixed kernel address
Step  7:   Kernel examines system call number, dispatches via pointer table
Step  8:   System call handler runs
Step  9:   Control returns to user-space library procedure (after TRAP instruction)
Step 10:   Library procedure returns to user program
Step 11:   User program cleans up stack (increments stack pointer)
```

### 1.6 MINIX 3 History and Design Philosophy

#### History

| Date/Version | Event |
|-------------|-------|
| Pre-MINIX | UNIX V6 source code widely studied (John Lions' booklet). AT&T V7 license prohibited source study in courses. Universities dropped UNIX study, taught only theory. |
| 1987 | **MINIX 1** released by Tanenbaum. Written from scratch (no AT&T code) for the IBM PC. Compatible with UNIX from user's perspective. Name = "mini-UNIX." |
| 1997 | **MINIX 2** released. Major changes: 16-bit real mode on 8088 with floppies --> 32-bit protected mode on 386 with hard disk. Described in 2nd edition of book. |
| 2004 | Tanenbaum became convinced software was too bloated and unreliable; revived MINIX development. |
| MINIX 3 | Major redesign: greatly restructured kernel, reduced size, emphasized modularity and reliability. Intended for PCs and embedded systems. |
| Linux connection | Linus Torvalds installed MINIX on his PC (1991), studied source, wrote terminal driver, disk driver, file system. Announced primitive kernel on comp.os.minix Aug. 25, 1991. Linux 1.0 released March 13, 1994. |

#### Design Philosophy

| Principle | Details |
|-----------|---------|
| **Readability over efficiency** | UNIX was designed to be efficient; MINIX was designed to be readable. Thousands of comments in code. |
| **Small kernel** | MINIX 3 kernel is well under 4,000 lines of executable code (vs. millions for Windows, Linux, FreeBSD). Fewer lines = fewer bugs (studies show 6--16 detected bugs per 1,000 executable lines). |
| **Modularity** | From first release: file system and memory manager run as user programs (not part of kernel). In MINIX 3: I/O device drivers also run as user programs (except clock driver). |
| **Reliability** | Device drivers moved out of kernel because kernel bugs are far more devastating than user-mode bugs. Studies found hundreds of kernel bugs in Linux/OpenBSD, overwhelmingly in device drivers (Chou et al., 2001; Engler et al., 2001). |
| **Compactness** | "Small is Beautiful." Originally did not require a hard disk. MINIX 3 needs only 200 MB disk partition (vs. 500 MB+ for small Linux). For embedded applications, no hard disk required. |
| **POSIX compliance** | Originally compatible with UNIX V7; evolved toward POSIX standard while maintaining backward compatibility. |
| **Mechanism vs. Policy separation** | Kernel provides mechanism (e.g., copying message bytes to I/O device registers); policy decisions made by user-space servers. |
| **Written in C** | Intended to be easy to port to various computers. |

### 1.7 Key Terminology Defined in Chapter 1

| Term | Definition |
|------|-----------|
| **Operating system** | Software layer that manages all parts of the system, shields programmers from hardware complexity, and provides a virtual machine easier to program. Usually runs in kernel mode. |
| **System programs** | Programs that manage the operation of the computer itself (as opposed to application programs) |
| **Application programs** | Programs that perform the actual work the user wants |
| **Kernel mode** (supervisor mode) | CPU mode in which all instructions are allowed; OS runs here; protected from user tampering by hardware |
| **User mode** | CPU mode in which I/O and certain other instructions are not allowed; user programs run here |
| **ISA** (Instruction Set Architecture) | The hardware and instructions visible to an assembly language programmer; also called machine language |
| **Microarchitecture** | Level where physical devices are grouped into functional units (registers, arithmetic logic unit, data path) |
| **Microprogram** | Software controlling the operation of the data path on some machines |
| **Process** | A program in execution |
| **Address space** | List of memory locations from min to max that a process can read and write |
| **Process table** | OS table (array or linked list of structures) storing all info about each process other than its address space |
| **Core image** | The address space of a (suspended) process |
| **Child process** | A process created by another process (the parent) |
| **PID** (Process IDentifier) | Unique identifier for a process |
| **Interprocess communication** | Communication and synchronization between cooperating processes |
| **Signal** | Software analog of hardware interrupts; mechanism for unexpected communication to a running process |
| **UID** (User IDentification) | Numeric identifier assigned to each authorized user |
| **GID** (Group IDentification) | Numeric identifier for a group of users |
| **Superuser** | Special UID with power to violate many protection rules |
| **System call** | Special instruction (trap) that transfers control from user mode to kernel mode to request OS services |
| **Trap** | Instruction that switches machine from user mode to kernel mode |
| **Directory** | A file containing a set of (i-number, ASCII name) pairs, used for grouping files |
| **Root directory** | Top of the directory hierarchy |
| **Absolute path name** | Path from root directory (starts with `/`) |
| **Relative path name** | Path from the current working directory |
| **Working directory** | The current directory of a process |
| **File descriptor** | Small integer returned when a file is opened; used in subsequent I/O operations |
| **i-number** | Unique number identifying each file; index into i-node table |
| **i-node** | Data structure telling who owns a file, where its disk blocks are, etc. |
| **Mounted file system** | A file system on removable media (or another partition) attached to the main directory tree |
| **Block special file** | Special file modeling devices with randomly addressable blocks (e.g., disks) |
| **Character special file** | Special file modeling devices that accept/output a character stream (e.g., printers, modems) |
| **Pipe** | Pseudofile connecting two processes for interprocess communication |
| **Shell** | Command interpreter; not part of the OS. Variants: sh, csh, ksh, zsh, bash |
| **Prompt** | Character (e.g., `$`) displayed by shell to indicate readiness for a command |
| **Standard input / Standard output** | Default input/output channels for a process (typically the terminal) |
| **Redirection** | Sending standard input/output to/from a file instead of the terminal |
| **Background job** | Process started with `&`; shell does not wait for completion |
| **Batch system** | System that collects jobs and runs them sequentially without user interaction |
| **Multiprogramming** | Multiple jobs in memory simultaneously; CPU switches between them |
| **Spooling** | Simultaneous Peripheral Operation On Line -- buffering I/O to disk |
| **Timesharing** | Variant of multiprogramming giving each user an interactive terminal |
| **POSIX** | Portable Operating System Interface (IEEE Standard 9945-1); defines minimal system call interface for conformant UNIX systems |
| **rwx bits** | Three permission bits: read, write, execute |
| **SETUID / SETGID bits** | Protection bits (04000 / 02000) that change effective UID/GID during program execution |
| **Effective UID/GID** | The UID/GID used for permission checks (may differ from real UID/GID when SETUID/SETGID is active) |
| **Real UID/GID** | The actual UID/GID of the user who started the process |
| **Canonical mode** | POSIX term for cooked mode (normal terminal input by lines with editing) |
| **Noncanonical mode** | POSIX term covering raw and cbreak modes |
| **Cooked mode** | Normal terminal mode: erase/kill characters work, CTRL-C/CTRL-\\ generate signals, CTRL-D = EOF |
| **Raw mode** | All special processing disabled; every character passed directly to program; partial lines returned |
| **Cbreak mode** | Editing disabled but signals (CTRL-C, CTRL-\\) enabled; partial lines returned |
| **Block cache** | Recently used disk blocks kept in main memory to avoid re-reading from disk |
| **Partition** (minor device) | Portion of a hard disk that can be mounted independently |
| **Monolithic system** | OS structured as a single program with no information hiding; any procedure can call any other |
| **Layered system** | OS organized as hierarchy of layers, each built upon the one below |
| **Virtual machine monitor** | Program running on bare hardware that provides multiple virtual copies of the hardware |
| **Exokernel** | Kernel-mode program that allocates physical resources to user-level VMs and enforces isolation |
| **Client-server model** (microkernel) | OS structure where most functions run as user-mode server processes; kernel handles only message passing |
| **Mechanism vs. policy** | Design principle: kernel provides mechanism (how to do something); user-space servers decide policy (what to do) |
| **Middleware** | Software bridging gap between local users and remote servers in heterogeneous networked environments |
| **Network operating system** | OS where users are aware of multiple machines; can log in remotely and copy files |
| **Distributed operating system** | OS appearing as a traditional uniprocessor system but actually composed of multiple processors |

---

## 2. Processes

### 2.1 The Process Model (2.1.1)

#### What Is a Process?

A **process** is an executing program, including the current values of the program counter, registers, and variables. Conceptually, each process has its own virtual CPU. In reality, the real CPU switches back and forth from process to process (multiprogramming), creating the illusion of parallelism (pseudoparallelism).

A process is an **activity** -- it has a program, input, output, and a state.

#### Process vs. Program

| Aspect | Program | Process |
|--------|---------|---------|
| Nature | A passive entity (algorithm in notation, like a recipe) | An active entity (activity of executing that algorithm) |
| Analogy | The recipe | The act of reading the recipe, fetching ingredients, baking |
| Multiplicity | A single program can be associated with multiple processes | A process executes exactly one program at a time (though it can switch via exec) |
| State | Has no state | Has state: program counter, registers, variables, open files |

**Key insight:** A process must not be programmed with built-in assumptions about timing, because the rate at which it performs computation is not uniform or reproducible.

#### Process Creation (2.1.2)

Four principal events cause process creation:

1. **System initialization** -- foreground processes (interactive) and background processes (daemons, e.g., web server) are created at boot
2. **Execution of a process creation system call** by a running process (e.g., `fork`)
3. **A user request** to create a new process (e.g., typing a command)
4. **Initiation of a batch job**

**The fork/exec model (MINIX 3 / UNIX):**

- `fork` creates an exact clone of the calling process (parent and child get the same memory image, environment strings, open files)
- The child then typically calls `execve` to change its memory image and run a new program
- **Why two steps?** To allow the child to manipulate file descriptors after fork but before exec (for I/O redirection)
- After fork, parent and child have **distinct address spaces** -- changes in one are not visible to the other (no writable memory is shared, though program text may be shared since it is read-only)

#### Process Termination (2.1.3)

Four conditions cause termination:

1. **Normal exit** (voluntary) -- process completes its work; calls `exit`
2. **Error exit** (voluntary) -- process discovers a fatal error (e.g., file not found)
3. **Fatal error** (involuntary) -- illegal instruction, referencing nonexistent memory, dividing by zero. In MINIX 3, a process can register to handle certain errors via signals instead of being terminated
4. **Killed by another process** (involuntary) -- another process issues the `kill` system call

Note: In MINIX 3, when a process terminates, its children are **not** automatically killed.

#### Process Hierarchies (2.1.4)

- A process has exactly **one parent** but zero or more children
- A process, its children, and further descendants form a **process group**
- Signals sent from the keyboard may be delivered to all members of the process group associated with that terminal
- Each process in a group can catch the signal, ignore it, or take the default action (be killed)

**MINIX 3 initialization hierarchy:**

1. Boot image contains **reincarnation server** and **init**
2. `init` executes `/etc/rc` to start drivers/servers via reincarnation server
3. Drivers and servers become children of reincarnation server (so they can be restarted if they crash)
4. `init` reads `/etc/ttytab`, forks a `getty` for each terminal
5. `getty` execs `login`; successful login execs the user's shell
6. User commands create children of the shell (grandchildren of init)

### 2.2 Process States (2.1.5)

#### The Three States

1. **Running** -- actually using the CPU at that instant
2. **Ready** -- runnable; temporarily stopped to let another process run
3. **Blocked** -- unable to run until some external event happens

Running and Ready are similar (process is willing to run); Blocked is fundamentally different (process cannot run even if CPU is idle).

#### State Diagram (ASCII)

```
                +-------------------------------------------+
                |                                           |
                v                                           |
         +-----------+     2. Scheduler picks      +-----------+
         |           |     another process         |           |
         |  Running  |-----( preemption )--------->|   Ready   |
         |           |                             |           |
         +-----------+                             +-----------+
              |                                         ^
              |                                         |
              | 1. Process blocks                       | 4. Input becomes
              |    for input                            |    available
              v                                         |
         +-----------+                                  |
         |           |----------------------------------+
         |  Blocked  |
         |           |
         +-----------+
```

#### Transitions

| Transition | From | To | Trigger |
|:---:|:---:|:---:|---|
| 1 | Running | Blocked | Process discovers it cannot continue (e.g., waiting for input); executes a block/pause system call, or reads from a pipe/terminal with no data available |
| 2 | Running | Ready | Scheduler decides the running process has run long enough (time quantum expired); preemption |
| 3 | Ready | Running | Scheduler picks this process to run (all others have had their fair share) |
| 4 | Blocked | Ready | External event the process was waiting for occurs (e.g., input arrives, I/O completes). If no other process is running, transition 3 is triggered immediately |

### 2.3 Process Table / PCB (2.1.6)

The operating system maintains a **process table** (array of structures), with one entry per process. Each entry is also called a **Process Control Block (PCB)**. In MINIX 3 the table is partitioned across three modules:

#### Kernel (Process Management) Fields

| Field | Purpose |
|-------|---------|
| Registers | Saved CPU register contents |
| Program counter | Next instruction to execute |
| Program status word | CPU status flags |
| Stack pointer | Top of the process's stack |
| Process state | Running, ready, or blocked |
| Current scheduling priority | Current priority level |
| Maximum scheduling priority | Highest priority this process can have |
| Scheduling ticks left | Remaining ticks in current quantum |
| Quantum size | Length of time quantum |
| CPU time used | Accumulated CPU time |
| Message queue pointers | For IPC message queues |
| Pending signal bits | Signals waiting to be delivered |
| Various flag bits | Miscellaneous status flags |
| Process name | Human-readable identifier |

#### Process Manager Fields

| Field | Purpose |
|-------|---------|
| Pointer to text segment | Code segment location |
| Pointer to data segment | Data segment location |
| Pointer to bss segment | Uninitialized data location |
| Exit status | Return code on termination |
| Signal status | Signal handling state |
| Process ID | Unique process identifier |
| Parent process | PID of parent |
| Process group | Group membership |
| Children's CPU time | Accumulated CPU time of children |
| Real UID / Effective UID | User identity |
| Real GID / Effective GID | Group identity |
| File info for sharing text | Shared text management |
| Bitmaps for signals | Signal masks |
| Various flag bits | Miscellaneous flags |
| Process name | Identifier |

#### File System Fields

| Field | Purpose |
|-------|---------|
| UMASK mask | Default file creation mask |
| Root directory | Root of filesystem for this process |
| Working directory | Current directory |
| File descriptors | Open file table entries |
| Real UID / Effective UID | User identity (FS perspective) |
| Real GID / Effective GID | Group identity (FS perspective) |
| Controlling tty | Terminal associated with process |
| Save area for read/write | Buffering for I/O operations |
| System call parameters | Parameters of current syscall |
| Various flag bits | Miscellaneous flags |

#### Interrupt Handling and Context Switching

When an interrupt occurs (9 steps):

1. Hardware stacks program counter, etc.
2. Hardware loads new program counter from interrupt vector
3. Assembly language procedure saves registers
4. Assembly language procedure sets up new stack
5. C interrupt service constructs and sends message
6. Message passing code marks waiting message recipient ready
7. Scheduler decides which process is to run next
8. C procedure returns to the assembly code
9. Assembly language procedure starts up new current process

### 2.4 Threads (2.1.7)

#### What Is a Thread?

A **thread** (also called a lightweight process) is a unit of execution within a process. It has its own program counter, registers, stack, and state. Multiple threads within the same process share the same address space, global variables, open files, and other resources.

- **Processes** are used to group resources together
- **Threads** are the entities scheduled for execution on the CPU

#### Why Threads Exist

- Allow multiple executions within the same process environment
- Example: A web browser can use multiple threads to request images concurrently -- since setup time dominates, parallelism greatly speeds performance
- Threads avoid the overhead of creating separate processes with separate address spaces

#### Thread vs. Process Comparison Table

| Attribute | Per-Process (Shared by all threads) | Per-Thread (Private to each thread) |
|-----------|-------------------------------------|-------------------------------------|
| Address space | Yes | No |
| Global variables | Yes | No |
| Open files | Yes | No |
| Child processes | Yes | No |
| Pending alarms | Yes | No |
| Signals and signal handlers | Yes | No |
| Accounting information | Yes | No |
| Program counter | No | Yes |
| Registers | No | Yes |
| Stack | No | Yes |
| State (running/ready/blocked) | No | Yes |

#### User-Level vs. Kernel-Level Threads

| Aspect | User-Level Threads | Kernel-Level Threads |
|--------|-------------------|---------------------|
| Management | Managed entirely in user space; kernel is unaware | Kernel maintains a thread table of all threads |
| Thread switching cost | Very fast -- handful of machine instructions, no system call needed | Full context switch required (change memory map, invalidate cache); orders of magnitude slower |
| Blocking behavior | If one thread blocks (e.g., on I/O or page fault), the kernel blocks the **entire process** | If one thread blocks, other threads in the same process can continue running |
| Scheduling | Thread scheduler inside the process decides which thread to run; no clock interrupts for thread preemption | Kernel picks which thread to run; can preempt threads with clock interrupts |
| Cross-process interleaving | Not possible within a quantum (e.g., A1, A2, A3, A1...) | Possible (e.g., A1, B1, A2, B2...) |
| Application-specific scheduling | Possible -- runtime system can make intelligent choices (e.g., prefer dispatcher thread) | Not possible -- kernel does not know what each thread does |
| Examples | POSIX P-threads (user-level), Mach C-threads | Kernel-managed POSIX threads |

#### Problems Introduced by Threads

- **fork semantics**: If parent has multiple threads, should the child? If yes, what about threads blocked on I/O?
- **Shared data structures**: One thread closing a file while another reads from it; concurrent memory allocation
- **Error reporting**: Global `errno` can be overwritten by another thread's system call
- **Signals**: Which thread receives a signal? Thread-specific vs. process-wide signals
- **Stack management**: Multiple threads need multiple stacks; kernel may not be aware of all stacks

### 2.5 Interprocess Communication (IPC) (2.2)

Three fundamental IPC issues:
1. How one process can **pass information** to another
2. Making sure processes **do not interfere** with each other in critical activities
3. Proper **sequencing** when dependencies exist

#### Race Conditions (2.2.1)

**Definition:** A **race condition** is a situation where two or more processes are reading or writing some shared data, and the final result depends on who runs precisely when.

**Example -- Print Spooler:**
- Spooler directory has numbered slots; shared variables `out` (next to print) and `in` (next free slot)
- Process A reads `in` = 7, stores it in local variable `next_free_slot`
- Clock interrupt; CPU switches to Process B
- Process B also reads `in` = 7, writes its filename in slot 7, sets `in` = 8
- Process A resumes, writes its filename in slot 7 (overwriting B's), sets `in` = 8
- **Result:** Process B's file is lost; it will never be printed

#### Critical Sections (2.2.2)

**Definition:** The **critical region** (or **critical section**) is the part of the program where shared memory/files are accessed.

**Four Conditions for a Good Solution:**

| # | Condition | Description |
|---|-----------|-------------|
| 1 | **Mutual Exclusion** | No two processes may be simultaneously inside their critical regions |
| 2 | **No Assumptions** | No assumptions may be made about speeds or the number of CPUs |
| 3 | **Progress** | No process running outside its critical region may block other processes |
| 4 | **Bounded Waiting** | No process should have to wait forever to enter its critical region |

#### Mutual Exclusion Mechanisms (2.2.3)

##### Comparison Table

| Mechanism | How It Works | Strengths | Weaknesses |
|-----------|-------------|-----------|------------|
| **Disabling Interrupts** | Process disables all interrupts on entering critical region, re-enables on leaving. No clock interrupts means no process switching. | Simple; useful for the kernel itself for a few instructions | Unwise to give user processes this power (one could disable and never re-enable, killing the system). Does not work on multiprocessors (only affects the CPU that executed the disable). Not a general mechanism for user processes. |
| **Lock Variables** | Shared variable (0 = free, 1 = locked). Process tests lock; if 0, sets to 1 and enters. | Simple concept | Contains the **same fatal flaw** as the spooler problem: between testing and setting, another process can intervene. Two processes can both see 0, both set to 1, and both enter the critical region. |
| **Strict Alternation** | Shared variable `turn` tracks whose turn it is. Each process busy-waits until `turn` equals its ID, then enters. Sets `turn` to the other process on exit. | Achieves mutual exclusion; avoids races | **Violates condition 3**: A process not in its critical region can block another. If one process is much slower, the faster one cannot enter twice in a row. Requires strict alternation. Uses busy waiting (spin lock), wasting CPU. |
| **Peterson's Solution** | Uses array `interested[N]` and shared `turn`. Before entering: set `interested[me] = TRUE`, `turn = me`, then wait while (`turn == me && interested[other] == TRUE`). On exit: `interested[me] = FALSE`. | Correct software-only solution. Satisfies all four conditions. Simpler than Dekker's algorithm. | Still uses **busy waiting** (wastes CPU time). Subject to the **priority inversion problem**: a high-priority process busy-waits while the low-priority process holding the lock never gets scheduled. |
| **TSL Instruction** | Hardware instruction `TSL RX,LOCK` atomically reads LOCK into register and sets LOCK to nonzero. CPU locks the memory bus during this operation. Process tests register: if was 0, enter; otherwise loop. | Works correctly on multiprocessors (memory bus is locked). Hardware-guaranteed atomicity. | Still uses **busy waiting**. Same priority inversion problem as Peterson's. |

##### Disabling Interrupts -- Detail

- With interrupts off, no clock interrupt can occur, so no process switch
- **Useful for the kernel** when updating internal variables/lists for a few instructions
- **Not appropriate for user processes**: giving users this power is dangerous; does not work on multiprocessors

##### Lock Variables -- Detail

- Test-then-set is **not atomic**: race condition between testing the lock (seeing 0) and setting it (to 1)
- Even re-checking before storing does not help -- the race just moves

##### Strict Alternation -- Detail

```
// Process 0                    // Process 1
while (TRUE) {                  while (TRUE) {
    while (turn != 0) ;             while (turn != 1) ;
    critical_region();               critical_region();
    turn = 1;                        turn = 0;
    noncritical_region();            noncritical_region();
}                               }
```

- **Busy waiting** on the turn variable = **spin lock**
- Violates condition 3: process 0 can be blocked by process 1's noncritical region

##### Peterson's Solution -- Detail

```c
#define N 2
int turn;
int interested[N];               // all initially FALSE

void enter_region(int process) {
    int other = 1 - process;
    interested[process] = TRUE;
    turn = process;
    while (turn == process && interested[other] == TRUE) ; // busy wait
}

void leave_region(int process) {
    interested[process] = FALSE;
}
```

- If both call `enter_region` simultaneously, whichever stores `turn` last will wait
- Correct: satisfies all four conditions

##### TSL Instruction -- Detail

```asm
enter_region:
    TSL REGISTER,LOCK    | copy LOCK to register, set LOCK to 1 (atomic)
    CMP REGISTER,#0      | was LOCK zero?
    JNE enter_region     | if nonzero, lock was set, so loop
    RET                  | return to caller; critical region entered

leave_region:
    MOVE LOCK,#0         | store 0 in LOCK
    RET                  | return to caller
```

#### Sleep and Wakeup (2.2.4)

Both Peterson's and TSL require **busy waiting**, which:
- Wastes CPU time
- Can cause the **priority inversion problem**: high-priority process H busy-waits; low-priority process L holds the lock but never gets scheduled because H is always running

**Solution:** Use blocking primitives instead of spinning.

- `sleep` -- system call that causes the caller to block (be suspended) until another process wakes it up
- `wakeup(process)` -- system call that wakes up the specified process

##### The Producer-Consumer Problem

Also known as the **bounded buffer problem**:

- Two processes share a common, fixed-size buffer (N slots)
- **Producer** puts items into the buffer; goes to sleep when buffer is full
- **Consumer** takes items out; goes to sleep when buffer is empty
- Shared variable `count` tracks items in buffer

**The fatal race condition:**

1. Buffer is empty; consumer reads `count` = 0
2. Scheduler switches to producer before consumer calls `sleep`
3. Producer inserts an item, increments count to 1
4. Producer reasons: count was just 0, so consumer must be sleeping; calls `wakeup(consumer)`
5. **But consumer is not yet asleep** -- the wakeup signal is **lost**
6. Consumer runs, sees its stale copy of count (0), calls `sleep` -- sleeps forever
7. Producer eventually fills buffer, calls `sleep` -- **both sleep forever** (deadlock)

**Quick fix:** A **wakeup waiting bit** -- set when wakeup is sent to an awake process. But this does not generalize to 3+ processes.

#### Semaphores (2.2.5)

Proposed by **E.W. Dijkstra (1965)**. A **semaphore** is an integer variable used to count the number of wakeups saved for future use.

**Two operations (both atomic/indivisible):**

| Operation | Behavior |
|-----------|----------|
| **down** (P) | If value > 0, decrement it and continue. If value = 0, put the process to sleep (without completing the down). Checking, changing, and possibly sleeping is a single atomic action. |
| **up** (V) | Increment the value. If one or more processes were sleeping on this semaphore, one is chosen (e.g., at random) and allowed to complete its down. The semaphore remains 0, but one fewer process is sleeping. No process ever blocks doing an up. |

**Atomicity** is guaranteed by implementing up/down as system calls with interrupts briefly disabled. On multiprocessors, each semaphore is protected by a lock variable using TSL.

**Binary semaphore:** A semaphore initialized to 1, used to ensure only one process at a time enters a critical region.

##### Solving Producer-Consumer with Semaphores

Uses **three semaphores:**

| Semaphore | Initial Value | Purpose |
|-----------|:---:|---------|
| `full` | 0 | Counts the number of slots that are full |
| `empty` | N | Counts the number of slots that are empty |
| `mutex` | 1 | Ensures mutual exclusion on buffer access |

```c
#define N 100
semaphore mutex = 1;   // controls access to critical region
semaphore empty = N;   // counts empty buffer slots
semaphore full = 0;    // counts full buffer slots

void producer(void) {
    while (TRUE) {
        item = produce_item();
        down(&empty);          // decrement empty count (block if 0)
        down(&mutex);          // enter critical region
        insert_item(item);
        up(&mutex);            // leave critical region
        up(&full);             // increment full count
    }
}

void consumer(void) {
    while (TRUE) {
        down(&full);           // decrement full count (block if 0)
        down(&mutex);          // enter critical region
        item = remove_item();
        up(&mutex);            // leave critical region
        up(&empty);            // increment empty count
        consume_item(item);
    }
}
```

**Two uses of semaphores shown here:**
1. `mutex` -- for **mutual exclusion** (ensuring only one process accesses the buffer at a time)
2. `full` and `empty` -- for **synchronization** (ensuring producer stops when buffer is full, consumer stops when empty)

**Danger:** If the two downs in the producer are reversed (`down(&mutex)` before `down(&empty)`), and the buffer is full, the producer blocks holding mutex. The consumer then blocks on mutex too. **Deadlock.**

#### Mutexes (2.2.6)

A **mutex** is a simplified semaphore that can be in one of two states: **unlocked** (0) or **locked** (all other values). Only 1 bit is needed in principle, though an integer is typically used.

**Two operations:**
- `mutex_lock` -- if unlocked, lock it and proceed; if locked, block the caller until it becomes unlocked
- `mutex_unlock` -- unlock the mutex; if multiple processes are blocked, one is chosen at random to acquire the lock

**Difference from semaphores:** Mutexes have no counting ability. They are used purely for mutual exclusion, not for synchronization/counting. Especially useful in user-space thread packages where they are easy and efficient to implement.

#### Monitors (2.2.7)

Proposed by **Brinch Hansen (1973)** and **Hoare (1974)**. A **monitor** is a collection of procedures, variables, and data structures grouped together in a special module/package.

**Key properties:**
- Processes may call monitor procedures, but **cannot directly access** the monitor's internal data structures from outside
- **Only one process can be active in a monitor at any instant** -- the compiler arranges mutual exclusion automatically (typically using a mutex or binary semaphore)
- Since the compiler handles mutual exclusion, it is much less error-prone than manual semaphore use

##### Condition Variables

Monitors alone provide mutual exclusion but not blocking. **Condition variables** add two operations:

| Operation | Behavior |
|-----------|----------|
| `wait(cv)` | The calling process blocks on condition variable `cv` and releases the monitor, allowing another process to enter |
| `signal(cv)` | Wakes up one process waiting on `cv` |

**What happens after signal?** Three proposals:

| Proposer | Rule |
|----------|------|
| **Hoare** | The newly awakened process runs immediately; the signaler is suspended |
| **Brinch Hansen** | The signal statement must be the final statement in the monitor procedure -- the signaler exits the monitor immediately |
| **Third approach** | The signaler continues; the awakened process runs only after the signaler exits |

**Condition variables vs. semaphores:** Condition variables are **not counters**. If a signal is done with no one waiting, **the signal is lost**. The wait must come before the signal. (Semaphores accumulate signals.)

##### Producer-Consumer with Monitors (Pidgin Pascal)

```
monitor ProducerConsumer
    condition full, empty;
    integer count;

    procedure insert(item: integer);
    begin
        if count = N then wait(full);
        insert_item(item);
        count := count + 1;
        if count = 1 then signal(empty)
    end;

    function remove: integer;
    begin
        if count = 0 then wait(empty);
        remove = remove_item;
        count := count - 1;
        if count = N - 1 then signal(full)
    end;

    count := 0;
end monitor;
```

**Why monitors avoid the sleep/wakeup race:** The automatic mutual exclusion on monitor procedures guarantees that if the producer discovers the buffer is full, it can complete the wait without the scheduler switching to the consumer in between.

**Limitations of monitors:**
- They are a **programming language construct** -- the compiler must recognize them (C, Pascal do not have monitors; Java does via `synchronized`)
- Not applicable to **distributed systems** with separate memories connected by a network

**Java's approach:** The `synchronized` keyword on methods provides monitor-like behavior, but uses `wait` and `notify` instead of condition variables. These are not subject to race conditions because they operate within synchronized methods.

#### Message Passing (2.2.8)

Uses two primitives (system calls, not language constructs):

```c
send(destination, &message);
receive(source, &message);
```

- `receive` can block if no message is available (or return an error code)
- Source can be `ANY` if the receiver does not care who sends

##### Design Issues

| Issue | Description |
|-------|-------------|
| **Lost messages** | Receiver sends an acknowledgement; if sender does not receive it within a timeout, it retransmits |
| **Lost acknowledgements** | Sender retransmits, causing duplicates. Solution: consecutive **sequence numbers** in each message; receiver ignores duplicates |
| **Addressing** | Processes can be addressed directly (by unique address), or via **mailboxes** (a buffer for a certain number of messages). When a mailbox is full, the sender is suspended. |
| **Authentication** | How can the client tell it is communicating with the real server and not an imposter? |
| **Performance** | Copying messages is slower than semaphore operations or entering a monitor. Optimization: limit message size to fit in registers (Cheriton, 1984) |
| **Buffering** | **Mailbox:** buffer N messages; sender blocks on full, receiver blocks on empty. **Rendezvous (no buffering):** send blocks until receive happens and vice versa; message copied directly. Simpler but less flexible -- sender and receiver must run in lockstep. |

**MINIX 3 uses rendezvous** (fixed-size messages) for OS internal communication. User IPC in MINIX 3/UNIX uses **pipes** (effectively mailboxes that do not preserve message boundaries).

##### Producer-Consumer with Message Passing

- N messages used (analogous to N buffer slots)
- Consumer starts by sending N **empty** messages to producer
- Producer receives an empty, fills it, sends back a full message
- Total messages in the system remains constant (bounded memory)
- If producer is faster: all messages become full, producer blocks waiting for empties
- If consumer is faster: all messages are empties, consumer blocks waiting for full messages

### 2.6 Classical IPC Problems (2.3)

#### The Dining Philosophers Problem (2.3.1)

**Problem statement:**
- Five philosophers sit around a circular table, each with a plate of spaghetti
- Between each pair of plates is one fork (5 forks total)
- A philosopher needs **two forks** to eat (left and right)
- Life cycle: think, get hungry, acquire both forks, eat, put down forks, think again
- **Goal:** Write a program for each philosopher that never deadlocks or starves

**Naive solution (WRONG):**
```c
void philosopher(int i) {
    while (TRUE) {
        think();
        take_fork(i);              // take left fork
        take_fork((i+1) % N);     // take right fork
        eat();
        put_fork(i);
        put_fork((i+1) % N);
    }
}
```
- **Deadlock:** If all five simultaneously take their left fork, none can take their right fork

**Failed fix -- pick up, check, put down, retry:**
- All philosophers could synchronize and repeatedly pick up/put down left forks forever = **starvation**
- Random delays help in practice (like Ethernet collision backoff) but are not guaranteed to work

**Correct solution approach (using semaphores):**

- Track each philosopher's state: `THINKING`, `HUNGRY`, `EATING`
- A philosopher may enter EATING state **only if neither neighbor is eating**
- Uses a `mutex` semaphore for critical regions and an array of semaphores `s[N]` (one per philosopher) for blocking hungry philosophers

```
test(i):
    if state[i] == HUNGRY && state[LEFT] != EATING && state[RIGHT] != EATING:
        state[i] = EATING
        up(&s[i])

take_forks(i):
    down(&mutex)
    state[i] = HUNGRY
    test(i)                  // try to acquire 2 forks
    up(&mutex)
    down(&s[i])              // block if forks not acquired

put_forks(i):
    down(&mutex)
    state[i] = THINKING
    test(LEFT)               // see if left neighbor can now eat
    test(RIGHT)              // see if right neighbor can now eat
    up(&mutex)
```

- **Deadlock-free** and allows **maximum parallelism** (two non-adjacent philosophers can eat simultaneously)

#### The Readers and Writers Problem (2.3.2)

**Problem statement:**
- Models access to a database (e.g., airline reservation system)
- **Multiple readers** may read the database simultaneously
- **A writer** must have exclusive access -- no other reader or writer may access the database while a writer is writing
- **Goal:** Program readers and writers correctly

**Solution approach (reader-priority variant):**

- Semaphore `db` (init 1) controls access to the database
- Semaphore `mutex` (init 1) controls access to the reader count `rc`
- First reader to arrive does `down(&db)` -- locks out writers
- Subsequent readers just increment `rc`
- Last reader to leave does `up(&db)` -- allows writers in

```c
semaphore mutex = 1, db = 1;
int rc = 0;                      // reader count

void reader(void) {
    while (TRUE) {
        down(&mutex);            // get exclusive access to rc
        rc++;
        if (rc == 1) down(&db);  // first reader locks out writers
        up(&mutex);
        read_database();
        down(&mutex);
        rc--;
        if (rc == 0) up(&db);   // last reader lets writers in
        up(&mutex);
        use_data_read();
    }
}

void writer(void) {
    while (TRUE) {
        think_up_data();
        down(&db);               // get exclusive access
        write_database();
        up(&db);                 // release access
    }
}
```

**Problem with this solution:** As long as readers keep arriving, the writer is **starved** -- it never gets access. A steady stream of readers arriving every 2 seconds (each taking 5 seconds) means the writer waits forever.

**Alternative (writer-priority):** When a reader arrives and a writer is waiting, the reader is suspended **behind** the writer. The writer waits only for currently active readers to finish, not for new arrivals. **Trade-off:** Less concurrency, lower performance, but writers are not starved. See Courtois et al. (1971) for details.

### 2.7 Scheduling (2.4)

#### When Scheduling Happens (2.4.1)

**Scheduling is absolutely required when:**

1. A process **exits**
2. A process **blocks** on I/O or a semaphore

**Scheduling usually happens (but is not strictly required) when:**

1. A new process is **created** (chance to reevaluate priorities)
2. An **I/O interrupt** occurs (a blocked process may now be ready)
3. A **clock interrupt** occurs (check if running process has run too long)

**Preemptive vs. Nonpreemptive:**

| Type | Behavior |
|------|----------|
| **Nonpreemptive** | Process runs until it blocks or voluntarily releases the CPU |
| **Preemptive** | Process runs for a maximum fixed time; if still running at the end, it is suspended and another is chosen. Requires a clock interrupt. |

#### Scheduling Goals by System Type

| Goal | All Systems | Batch | Interactive | Real-Time |
|------|:-----------:|:-----:|:-----------:|:---------:|
| **Fairness** -- give each process a fair share | X | | | |
| **Policy enforcement** -- carry out stated policy | X | | | |
| **Balance** -- keep all parts of the system busy | X | | | |
| **Throughput** -- maximize jobs per hour | | X | | |
| **Turnaround time** -- minimize submission-to-completion time | | X | | |
| **CPU utilization** -- keep the CPU busy | | X | | |
| **Response time** -- respond to requests quickly | | | X | |
| **Proportionality** -- meet users' expectations of what should be fast/slow | | | X | |
| **Meeting deadlines** -- avoid losing data | | | | X |
| **Predictability** -- avoid quality degradation (e.g., multimedia jitter) | | | | X |

#### Scheduling Algorithms -- Comprehensive Comparison Table

| Algorithm | Type | How It Works | Preemptive? | Strengths | Weaknesses |
|-----------|------|-------------|:-----------:|-----------|------------|
| **First-Come First-Served (FCFS)** | Batch | Single queue; processes run in arrival order until they block or finish | No | Simple to understand and implement; fair in arrival-order sense | One long compute-bound process delays all I/O-bound processes behind it; poor for mixed workloads |
| **Shortest Job First (SJF)** | Batch | Pick the job with the shortest known run time; run it to completion | No | **Provably optimal** minimum average turnaround time when all jobs are available simultaneously | Requires knowing run times in advance; only optimal when all jobs available at once; not practical for interactive |
| **Shortest Remaining Time Next (SRTN)** | Batch | Preemptive SJF: when a new job arrives, if its total time < current process's remaining time, preempt | Yes | Allows new short jobs to get good service immediately; better than SJF for staggered arrivals | Requires knowing run times in advance; overhead of frequent preemption |
| **Round Robin** | Interactive | Each process gets a fixed time quantum; after quantum expires, process goes to end of queue | Yes | Simple; fair; good for interactive -- no process can hog CPU | Setting quantum too short wastes CPU on context switches; too long gives poor interactive response. Typical compromise: 20-50 ms |
| **Priority Scheduling** | Interactive | Each process has a priority; highest-priority runnable process runs. Priorities can be static or dynamic. | Yes (usually) | Can give better service to important or I/O-bound processes (e.g., priority = 1/f where f = fraction of quantum used) | Lower-priority processes can **starve** if priorities are not adjusted. Need aging or periodic priority boost. |
| **Multiple Queues** | Interactive | Multiple priority classes with increasing quantum sizes (1, 2, 4, 8...). Process that uses its full quantum is demoted to next lower class. | Yes | Efficient for CPU-bound processes (fewer swaps); interactive processes stay in high-priority class; reduced context-switch overhead | Complex; can be gamed (user types carriage returns to get boosted); need mechanism to re-promote interactive processes |
| **Shortest Process Next** | Interactive | Estimate each process's next CPU burst using **aging**: `aT_old + (1-a)T_measured`. Run the one with shortest estimate. | Varies | Applies SJF principle to interactive systems; gives good response to short commands | Requires estimation of burst length; estimates may be inaccurate; new processes have no history |
| **Guaranteed Scheduling** | Interactive | Promise each of n users 1/n of CPU. Track ratio of actual/entitled CPU time. Run process with lowest ratio. | Yes | Real, enforceable promise to users; mathematically fair | Overhead of tracking CPU time per process; complex to implement; may not optimize throughput |
| **Lottery Scheduling** | Interactive | Give processes lottery tickets; draw random ticket each scheduling decision; winner gets CPU. More tickets = higher probability. | Yes | Simple; responsive (new processes immediately eligible); proportional share is clear (fraction f of tickets = fraction f of CPU); processes can exchange tickets | Nondeterministic -- short-term variance; not suitable for hard real-time |
| **Fair-Share Scheduling** | Interactive | Schedule per **user**, not per process. Each user gets their promised fraction regardless of how many processes they run. | Yes | Prevents one user with many processes from dominating; enforces per-user fairness | More complex than per-process scheduling; requires tracking per-user CPU allocation |

#### Detailed Algorithm Notes

##### First-Come First-Served (FCFS)

- Single linked list of ready processes
- Pick from front, add to end
- **Example problem:** One compute-bound process (1 sec bursts) + many I/O-bound processes (1000 disk reads each). Each I/O process reads only 1 block per second -- takes 1000 sec. With preemption at 10 ms, I/O processes would finish in ~10 sec.

##### Shortest Job First (SJF)

- **Provably optimal** for average turnaround time when all jobs are available simultaneously
- Proof: with jobs of times a, b, c, d, mean turnaround = (4a + 3b + 2c + d)/4, so the shortest job should go first
- **Not optimal** when jobs arrive at different times

##### Shortest Remaining Time Next (SRTN)

- Preemptive version of SJF
- When a new job arrives, compare its total time to the current process's remaining time
- If new job is shorter, preempt

##### Round Robin

- **Quantum too short** (e.g., 4 ms with 1 ms context switch) = 20% overhead wasted on switching
- **Quantum too long** (e.g., 100 ms with 10 users) = last user waits 1 second
- If quantum > mean CPU burst, preemption rarely happens, and switches occur only when logically necessary (blocking)
- **Sweet spot:** 20-50 ms

##### Priority Scheduling

- **Static priorities:** Assigned by rank (generals = 100, colonels = 90...) or by payment ($100/hr = high, $50/hr = low)
- **Dynamic priorities:** Set priority to 1/f where f = fraction of quantum used. Process using 1 ms of 50 ms quantum gets priority 50; process using full quantum gets priority 1. Favors I/O-bound processes.
- Often combined with round-robin within each priority class
- **MINIX 3:** 16 priority classes; OS components (drivers, servers) get higher priority than user processes; priorities can change during execution

##### Multiple Queues

- Originated in CTSS (where process switching was very expensive -- swap to disk)
- Priority classes with quantum sizes: class 1 = 1 quantum, class 2 = 2 quanta, class 3 = 4 quanta, etc.
- Process that uses all its quanta is **demoted** one class
- **Example:** Process needing 100 quanta: gets 1 + 2 + 4 + 8 + 16 + 32 + 37 = 100 quanta in only 7 swaps (vs. 100 with round-robin)
- **Re-promotion:** Typing carriage return moves process to highest class (assuming it is becoming interactive)

##### Shortest Process Next

- Uses **aging** to estimate next CPU burst: estimate = aT_old + (1-a)T_new
- With a = 1/2: successive estimates are T0, T0/2 + T1/2, T0/4 + T1/4 + T2/2, ...
- Weight of old values decays exponentially
- Easy to implement when a = 1/2: add new value to estimate, shift right 1 bit

##### Guaranteed Scheduling

- With n users/processes, each entitled to 1/n of CPU
- Track: ratio = actual_CPU_time / entitled_CPU_time
- Run process with lowest ratio
- Ratio 0.5 = process has had half its share; ratio 2.0 = process has had double

##### Lottery Scheduling

- Scheduling decision = random lottery draw among outstanding tickets
- System holds lottery ~50 times/sec; winner gets 20 ms
- 20 tickets out of 100 = ~20% of CPU in the long run
- **Ticket transfer:** Client can give tickets to server to speed up its work; server returns them when done
- **Application:** Video server with processes at 10, 20, 25 fps -- allocate 10, 20, 25 tickets for correct proportional sharing

##### Fair-Share Scheduling

- **Per-user** scheduling, not per-process
- User 1 (4 processes A,B,C,D) and User 2 (1 process E), each promised 50%:
  - Sequence: A E B E C E D E A E B E C E D E ...
- If user 1 entitled to 2x user 2: A B E C D E A B E C D E ...

#### Scheduling in Real-Time Systems (2.4.4)

- **Hard real-time:** Absolute deadlines that must be met
- **Soft real-time:** Missing occasional deadlines is tolerable but undesirable
- Programs divided into short-lived processes with predictable, known-in-advance behavior
- **Schedulability test:** Given m periodic events, event i with period P_i requiring C_i CPU seconds:
  ```
  Sum(C_i / P_i) <= 1  for i = 1..m
  ```
  If this holds, the system is schedulable.
- **Example:** Events with periods 100ms, 200ms, 500ms requiring 50ms, 30ms, 100ms respectively: 0.5 + 0.15 + 0.2 = 0.85 < 1 (schedulable). A fourth event at 1s period can use up to 150ms.
- **Static scheduling:** Decisions made before system runs (requires perfect advance information)
- **Dynamic scheduling:** Decisions at run time (no such restrictions)

#### Policy vs. Mechanism (2.4.5)

**Problem:** The scheduler may not know which child processes of a parent are most important. The parent knows, but has no way to communicate this.

**Solution:** **Separate scheduling mechanism from scheduling policy.**
- The **mechanism** (scheduling algorithm) is in the kernel and is parameterized
- The **policy** (parameter values, e.g., priorities of children) is set by user processes
- Example: Kernel provides priority scheduling + a system call for a process to set/change the priorities of its children

#### Thread Scheduling (2.4.6)

##### User-Level Thread Scheduling

- Kernel picks a process (e.g., A) and gives it a quantum
- **Thread scheduler inside A** decides which thread to run (e.g., A1)
- No clock interrupts for threads -- a thread runs until it yields or the process quantum expires
- If thread uses up entire process quantum, kernel picks another process
- **Sequence example** (50 ms quantum, 5 ms per thread burst): A1, A2, A3, A1, A2, A3, A1, A2, A3, A1, then switch to B
- **Not possible:** A1, B1, A2, B2 (cannot interleave threads of different processes within a quantum)
- Can use application-specific scheduling (e.g., prefer dispatcher thread in a web server)

##### Kernel-Level Thread Scheduling

- Kernel picks a **specific thread** to run, regardless of which process it belongs to
- Thread gets its own quantum; forcefully suspended if it exceeds it
- **Possible sequence:** A1, B1, A2, B2, A3, B3 (can interleave threads of different processes)
- Kernel may prefer threads from the same process as one that just blocked (cheaper -- same memory map, cache not spoiled)

##### Performance Comparison

| Aspect | User-Level | Kernel-Level |
|--------|-----------|-------------|
| Thread switch cost | Handful of machine instructions | Full context switch (change memory map, invalidate cache) -- orders of magnitude slower |
| Blocking behavior | One thread blocking blocks entire process | Other threads in same process continue |
| Scheduling intelligence | Application-specific (runtime system knows what each thread does) | Generic (kernel does not know thread roles, but can assign different priorities) |
| Clock preemption of threads | No (thread runs until it yields) | Yes (kernel can preempt with clock interrupt) |

---

## 3. Input/Output

### 3.1 I/O Hardware Principles (Section 3.1)

#### I/O Device Taxonomy

I/O devices are divided into two fundamental categories:

| Property | Block Devices | Character Devices |
|---|---|---|
| **Data unit** | Fixed-size blocks (512 -- 32,768 bytes) | Stream of characters |
| **Addressable** | Yes -- each block has its own address | No -- no addressing |
| **Seek operation** | Yes -- can read/write any block independently | No seek operation |
| **Examples** | Disks (hard, floppy, CD-ROM) | Printers, mice, keyboards, network interfaces |
| **OS abstraction** | File system deals with abstract block devices | Stream-oriented interface |

**Note**: The classification is imperfect. Some devices (e.g., clocks) fit neither category -- they just cause interrupts at defined intervals. Tapes are borderline: they contain blocks but sequential access makes random use impractical.

#### Device Controllers

A device controller (adapter) is the **electronic component** that mediates between the CPU and the mechanical device:

```
  Monitor    Keyboard    USB/CD-ROM    Hard disk
     |          |            |             |
  Video     Keyboard       USB          Hard disk
  controller controller  controller    controller
     |__________|____________|_____________|
                        Bus
     |__________________________________________|
    CPU                                      Memory
```

**Key points**:
- The OS almost always deals with the **controller**, not the device itself
- Controllers convert serial bit streams into blocks of bytes
- The controller assembles data bit-by-bit in an internal buffer, verifies checksums (ECC), then makes the block available to the CPU
- Modern disk controllers contain megabytes of cache memory and can read-ahead speculatively
- Personal computers/servers use a **bus model**; large mainframes use specialized **I/O channels** (dedicated I/O computers)

#### Memory-Mapped I/O vs. Port-Based I/O

Each controller has registers for communicating with the CPU. Two schemes exist for CPU-controller communication:

| Aspect | Port-Based (Separate) I/O | Memory-Mapped I/O | Hybrid |
|---|---|---|---|
| **Address space** | Separate I/O port space | Single unified address space | Memory-mapped data buffers + separate I/O ports for control registers |
| **Instructions** | Special `IN REG,PORT` / `OUT PORT,REG` | Normal `MOV` and memory instructions | Both |
| **Address lines** | Uses separate signal line to distinguish I/O vs. memory | Every module compares address to its range | Both methods |
| **History** | IBM 360, most early mainframes | PDP-11, introduced the concept | **Pentium/IBM PC**: addresses 640K--1M for device buffers, ports 0--64K |
| **Advantage** | Clear separation; no ambiguity | Can use any memory instruction; C/C++ can access device registers with pointers; no special assembly needed | Best of both worlds |
| **Disadvantage** | Requires special instructions (only assembly); cannot use pointer-based access | Must ensure no memory is assigned to I/O addresses; caching must be disabled for those addresses | More complex |

**How it works at the bus level**: The CPU puts the desired address on the bus address lines and asserts a READ signal. A second signal line tells whether I/O space or memory space is needed. The appropriate device or memory responds.

#### Interrupts

**Problem with polling**: The CPU can test status bits in a loop (busy waiting/polling) to detect when a device is ready, but this wastes CPU time and is unacceptable except in small dedicated systems.

**Interrupt mechanism**:

1. A device controller drives one of the system's **IRQ (Interrupt ReQuest) lines** on the bus when an operation completes
2. The CPU is interrupted and starts the **interrupt handler**
3. The interrupt handler informs the OS that I/O is complete
4. The OS checks status bits to verify success, harvests data or initiates a retry

**Practical details**:
- Pentium-class PCs have only **15 IRQ lines** available for I/O devices
- Older systems required manual IRQ setting via switches/jumpers, leading to conflicts
- **Plug 'n Play**: BIOS automatically assigns IRQs at boot time to avoid conflicts

#### Direct Memory Access (DMA)

**Why DMA exists**: Without DMA, the CPU must transfer data byte-by-byte from a controller's buffer to memory via a programmed loop -- wasteful for high-volume devices like disks.

**DMA controller registers**:
- Memory address register
- Byte count register
- Control registers (I/O port, transfer direction, transfer unit size, burst count)

**Without DMA (programmed I/O)**:
```
1. Controller reads block from disk into controller's internal buffer
2. Controller verifies checksum
3. Controller interrupts CPU
4. CPU copies data byte/word at a time from controller buffer to memory (loop)
```

**With DMA**:
```
Step 1: CPU programs DMA controller (address, count, direction)
        CPU tells disk controller to read data into its buffer
Step 2: DMA controller issues read request to disk controller over bus
Step 3: Disk controller writes data directly to memory address
Step 4: Disk controller sends acknowledgment to DMA controller
        DMA increments address, decrements count
        Repeat steps 2-4 until count = 0
Step 5: DMA controller interrupts CPU -- data is already in memory
```

**Why the controller needs an internal buffer** (two reasons):
1. **Checksum verification**: Can verify data integrity before initiating any transfer
2. **Timing decoupling**: Bits arrive from disk at a constant rate; if the bus is busy, data would be lost without buffering

**Argument against DMA**: On systems where the CPU is far faster than the DMA controller and has nothing else to do, programmed I/O can be faster. Eliminating the DMA controller also saves money (important for embedded systems).

### 3.2 I/O Software Principles (Section 3.2)

#### Goals of I/O Software

| Goal | Description |
|---|---|
| **Device independence** | Programs should access any I/O device without specifying it in advance. `sort <input >output` works whether input is floppy, IDE disk, SCSI disk, or keyboard. |
| **Uniform naming** | File/device names are strings or integers, not dependent on the device. In UNIX/MINIX 3, disks integrate into the file hierarchy -- a floppy mounted at `/usr/ast/backup` is addressed by path name like any file. |
| **Error handling** | Errors should be handled **as close to the hardware as possible**. Controller tries to correct -> driver retries -> only if lower layers fail, upper layers are told. Many errors are transient (dust on read head). |
| **Synchronous vs. asynchronous** | Physical I/O is asynchronous (interrupt-driven). User programs expect blocking (synchronous) calls. The OS must make interrupt-driven operations **look blocking** to user programs. |
| **Buffering** | Data from devices often cannot go directly to its final destination. Buffering decouples production rate from consumption rate, prevents underruns, but involves copying and impacts performance. |
| **Shared vs. dedicated devices** | Disks are sharable (multiple users, concurrent open files). Tape drives must be dedicated to one user. The OS must handle both, and dedicated devices introduce deadlock potential. |

#### The Four Layers of I/O Software

```
+-----------------------------------------+
|        User-space I/O software          |  Layer 4 (top)
+-----------------------------------------+
|  Device-independent operating system SW |  Layer 3
+-----------------------------------------+
|           Device drivers                |  Layer 2
+-----------------------------------------+
|         Interrupt handlers              |  Layer 1 (bottom)
+-----------------------------------------+
|             Hardware                    |
+-----------------------------------------+
```

| Layer | Functions | Details |
|---|---|---|
| **User-space I/O software** | Make I/O calls; format I/O; spooling | Library procedures (e.g., `printf`, `scanf`); spooling daemons for dedicated devices (printers, mail); `write()` library call wraps system call |
| **Device-independent software** | Naming, protection, blocking, buffering, allocation | Uniform driver interface; maps symbolic device names to drivers (major/minor device numbers); manages dedicated device allocation; provides uniform block size to higher layers |
| **Device drivers** | Set up device registers; check status | One per device type; translates abstract requests (read block N) into concrete controller commands; may queue requests; blocks waiting for interrupt; checks for errors; returns status |
| **Interrupt handlers** | Wake up driver when I/O completed | Hidden deep in OS; on interrupt, does whatever is needed, then unblocks the sleeping driver (via semaphore up, signal on condition variable, or send message) |
| **Hardware** | Perform the I/O operation | Physical device and controller execute the transfer |

**Flow of control**: User program -> device-independent software (check buffer cache) -> device driver (issue request to hardware) -> process blocks -> hardware performs I/O -> interrupt -> interrupt handler wakes driver -> data returned up the chain.

#### Device Drivers

**What they do**: Each driver handles one device type (or one class of closely related devices). It accepts abstract requests from device-independent software above and translates them into specific controller commands.

**Driver operation sequence**:
1. Check that input parameters are valid; return error if not
2. Translate abstract request to concrete terms (e.g., for disk: determine cylinder, check motor, check arm position)
3. Issue commands to controller by writing to device registers
4. Either block (waiting for interrupt) or complete immediately (e.g., scrolling a display)
5. On completion, check for errors
6. Pass data to device-independent software if applicable
7. Return status; start next queued request or block waiting for new request

**Interface requirements**:
- All block drivers must support a standard block-device interface
- All character drivers must support a standard character-device interface
- Standard interfaces make it easy to plug in new drivers

**MINIX 3 design decision**: Unlike traditional UNIX where drivers run in the kernel (best performance, worst reliability -- a bug crashes the whole system), MINIX 3 runs each device driver as a **separate user-mode process** for enhanced reliability. Performance cost is ~5--10%.

#### Device-Independent I/O Software

| Function | Description |
|---|---|
| **Uniform interfacing for device drivers** | Standard interface that all drivers must support. In UNIX/MINIX 3: devices have major device number (selects driver) and minor device number (selects unit). Devices appear as named objects in the file system with `rwx` protection bits. |
| **Buffering** | Block devices: OS holds partial writes until a full block is ready. Character devices: buffer output faster than device can consume; buffer keyboard input arriving before it is needed. |
| **Error reporting** | Many errors are device-specific (handled by driver). If driver cannot handle it: file read error may be reported to caller; critical system structure error may require error message + termination. |
| **Allocating and releasing dedicated devices** | Processes `open` special files for dedicated devices. If device is unavailable, open fails. `close` releases the device. |
| **Device-independent block size** | Different disks have different sector sizes. This layer hides that fact: treats multiple sectors as a single logical block. Higher layers see uniform block size regardless of physical sector size. |

#### User-Space I/O Software

Two major components:

1. **Library procedures**: `write()`, `printf()`, `scanf()` -- linked with user programs. `printf` formats strings then calls `write`. `scanf` reads/parses input.

2. **Spooling system**: For dedicated devices like printers. A **daemon** process has exclusive permission to use the printer's special file. Users write to a **spooling directory**; the daemon prints files from there. Eliminates the problem of a process holding a device open indefinitely. Also used for email (mail daemon, mail spool directory).

### 3.3 Deadlocks (Section 3.3)

#### Definition

> **A set of processes is deadlocked if each process in the set is waiting for an event that only another process in the set can cause.**

Because all processes are waiting, none can cause any events to wake others. All wait forever.

**Classic example**: Process A holds the scanner, requests the CD recorder. Process B holds the CD recorder, requests the scanner. Both blocked forever.

#### Resource Types

| Type | Definition | Example | Deadlock Relevance |
|---|---|---|---|
| **Preemptable** | Can be taken away from the owning process with no ill effects | Memory (can swap out a process) | Deadlocks involving preemptable resources can usually be resolved by reallocating |
| **Nonpreemptable** | Cannot be taken away without causing computation to fail | CD recorder mid-burn; printer mid-job | Deadlocks involve nonpreemptable resources -- the primary focus |

**Sequence of resource use**:
1. **Request** the resource (block if unavailable)
2. **Use** the resource
3. **Release** the resource

#### The Four Conditions for Deadlock (Coffman et al., 1971)

ALL four must hold simultaneously for (resource) deadlock to occur:

| # | Condition | Description | Policy Question |
|---|---|---|---|
| 1 | **Mutual exclusion** | Each resource is assigned to exactly one process or is available | Can a resource be shared? |
| 2 | **Hold and wait** | Processes holding resources can request additional resources | Can a process hold one and ask for another? |
| 3 | **No preemption** | Resources cannot be forcibly taken away; must be explicitly released | Can resources be taken away? |
| 4 | **Circular wait** | A circular chain of 2+ processes, each waiting for a resource held by the next | Can circular waits exist? |

#### Resource Allocation Graphs

Directed graphs model deadlock (Holt, 1972):
- **Processes** = circles
- **Resources** = squares
- **Arc from resource to process** = resource is held by that process
- **Arc from process to resource** = process is waiting for that resource
- **A cycle in the graph = deadlock** (for single-instance resources)

```
  [R] ---> (A)       Resource R held by Process A

  (B) ---> [S]       Process B waiting for Resource S

  (C) ---> [T] ---> (D) ---> [U] ---> (C)    DEADLOCK (cycle C-T-D-U-C)
```

#### Four Deadlock Strategies -- Comparison

| Strategy | How It Works | Tradeoffs |
|---|---|---|
| **1. Ostrich Algorithm** | Ignore the problem entirely. Pretend deadlocks do not happen. | Used by UNIX, MINIX 3, Windows. Practical when deadlocks are rare (once every 5 years) vs. system crashes from other causes (once a week). Avoids paying performance/convenience penalties. Most engineers prefer this when cost of prevention exceeds cost of deadlocks. |
| **2. Detection and Recovery** | Let deadlocks occur. Monitor resource requests/releases. Check resource graph for cycles. Kill processes in the cycle until it breaks. Cruder variant: kill any process blocked > 1 hour. | Used on large mainframes. Requires maintaining resource graph. Recovery means killing processes (losing their work). |
| **3. Prevention** | Structurally negate one of the four necessary conditions so deadlocks are impossible by design. | Overly restrictive. Each approach has significant drawbacks (see prevention table below). |
| **4. Avoidance (Banker's Algorithm)** | Analyze each resource request dynamically. Grant only if the resulting state is "safe" (a completion sequence exists for all processes). | Requires advance knowledge of each process's maximum resource needs -- rarely available in practice. Number of processes must be fixed. Resources can vanish (hardware failures). Theoretically wonderful, practically useless for general-purpose systems. |

#### Deadlock Prevention -- Attacking Each Condition

| Condition Attacked | Approach | How It Works | Problems |
|---|---|---|---|
| **Mutual exclusion** | Spool everything | Use daemons (e.g., printer spooler) so only the daemon requests the physical device | Not all devices can be spooled; competition for spool disk space can itself deadlock |
| **Hold and wait** | Request all resources initially | Process must request ALL resources before starting. If any unavailable, nothing is allocated. | Processes often don't know needs in advance; ties up resources far longer than necessary (e.g., output tape idle for an hour during computation) |
| **Hold and wait** (variant) | Release before requesting | Process must release all currently held resources before requesting new ones, then request everything at once | Same fundamental problems |
| **No preemption** | Take resources away | Forcibly remove resources from processes | Often impossible (can't take a printer mid-job) or causes computation failure |
| **Circular wait** | Order resources numerically | All requests must be in ascending resource number order. No process can request a resource lower than what it already holds. | May be impossible to find a satisfactory ordering; number of resources and uses may be too large; negates fungibility (a perfectly good available copy of a resource may be inaccessible) |

#### Banker's Algorithm -- Step by Step

**Concept** (Dijkstra, 1965): Like a small-town banker with limited cash granting lines of credit. The banker does not need enough cash for all customers at once -- he just needs to ensure he can always find a sequence to satisfy everyone.

**Single resource version**:

Given processes with current holdings ("Has") and maximum needs ("Max"), and a number of free units:

```
Example:     Has   Max        Has   Max        Has   Max
         A:   0     6     A:   1     6     A:   1     6
         B:   0     5     B:   1     5     B:   2     5
         C:   0     4     C:   2     4     C:   2     4
         D:   0     7     D:   4     7     D:   4     7
         Free: 10         Free: 2           Free: 1

         (a) Safe          (b) Safe          (c) UNSAFE
```

State (b) is safe: 2 free units -> give C 2 more (C finishes, releases 4) -> now 4 free -> give B or D -> and so on.

State (c) is unsafe: only 1 free unit; no process's remaining need can be met.

**Multiple resource version -- algorithm**:

Given:
- Matrix of **resources assigned** to each process
- Matrix of **resources still needed** by each process
- Vectors: **E** (existing resources), **P** (possessed/in-use), **A** (available = E - P)

**Algorithm to check if a state is safe**:

```
1. Find a row R in the "still needed" matrix whose needs are ALL <= A
   (i.e., a process that can finish with what's available).
   If no such row exists -> DEADLOCK (unsafe state).

2. Assume that process finishes: mark it terminated,
   add ALL its held resources back to A.

3. Repeat steps 1-2 until:
   - All processes marked terminated -> state is SAFE
   - No eligible process found -> state is UNSAFE
```

**When a request arrives**: Tentatively grant it, recompute the matrices, run the safety check. If safe, grant for real. If unsafe, postpone the request.

**Example** (from Fig. 3-15):

```
Resources assigned:              Resources still needed:
       Tape Plotter Printer CD        Tape Plotter Printer CD
  A:    3     0       1     1     A:    1     1       0     0
  B:    0     1       0     0     B:    0     1       1     2
  C:    1     1       1     0     C:    3     1       0     0
  D:    1     1       0     1     D:    0     0       1     0
  E:    0     0       0     0     E:    2     1       1     0

  E = (6, 3, 4, 2)    P = (5, 3, 2, 2)    A = (1, 0, 2, 0)
```

Check: Can D finish? D needs (0,0,1,0), A=(1,0,2,0) -- YES. D finishes, A becomes (2,1,2,1). Then A or E can finish, and so on. State is safe.

**Practical limitations**:
- Processes rarely know maximum resource needs in advance
- Number of processes is dynamic (users log in/out)
- Resources can vanish (hardware failures)
- Few, if any, real systems use the banker's algorithm

**Two-phase locking** (practical alternative for databases): Phase 1: try to lock all needed records; if any is locked, release everything and restart. Phase 2: perform updates and release locks. Not applicable to real-time or process control systems.

#### MINIX 3 Deadlock Handling

MINIX 3 follows the **ostrich algorithm** -- it ignores the problem, same as UNIX. However, within the OS internals:
- User processes use only `sendrec` (send + receive) to prevent locking on bare `receive`
- Servers communicate with drivers via `send`/`sendrec`; drivers communicate with the kernel system task the same way -- creating a strict hierarchy that prevents circular wait on messages
- The `notify` primitive is nonblocking for "upstream" communication
- Lock files in `/usr/spool/locks/` and POSIX advisory file locking are available but **not enforceable** -- they depend on process good behavior

### 3.4 Disk Hardware and Software (Sections 3.7.1 -- 3.7.3)

#### Disk Geometry

| Concept | Description |
|---|---|
| **Cylinder** | All tracks at the same radial position across all platters |
| **Track** | One circular ring on one surface; one track per head per cylinder |
| **Sector** | Subdivision of a track; typically 512 bytes; 8--32 sectors/track (floppy) to hundreds (hard disk) |
| **Data density** | Higher on inner tracks; some designs change drive current for inner tracks |
| **Zones** | Modern disks have 20+ zones; outer zones have more sectors/track than inner zones, making more efficient use of surface area |
| **Logical Block Addressing (LBA)** | Sectors numbered consecutively from 0, ignoring physical geometry. Necessary because published geometry is a fiction (e.g., all large disks claim 16383 cylinders, 16 heads, 63 sectors = 8 GB regardless of actual size) |

**Overlapped seeks**: A controller can initiate seeks on multiple drives simultaneously. Hard disks with integrated controllers can operate truly in parallel (up to the point of bus transfer).

#### RAID Levels

| RAID Level | Technique | Speed | Redundancy | Description |
|---|---|---|---|---|
| **RAID 0** | Striping | ~Nx faster (N drives) | None | Data split across drives (even sectors to drive 1, odd to drive 2, etc.). Best for large block reads/writes. No gain for single-sector requests. |
| **RAID 1** | Mirroring | No speedup (possibly faster reads) | 100% duplication | All data written to both drives. If one drive has a read error, the other provides correct data. Drives are typically hot-swappable. |
| **Higher levels** (e.g., ECC-based) | Bit-level striping + error-correcting codes | ~(N-M)x faster (N data + M parity drives) | ECC recovery | Example: 7 drives, 4 for data nybbles, 3 for 3-bit ECC. A missing drive = one bad bit, correctable by ECC. System keeps running during hot-swap maintenance. |

**Key concepts**:
- RAID = Redundant Array of Independent Disks (originally "Inexpensive")
- Basic idea: box of disks + RAID controller replaces single disk
- Can improve both speed and reliability
- Drives are typically **hot-swappable** (replaceable without powering down)

#### Disk Access Time Components

```
Total access time = Seek time + Rotational delay + Data transfer time
```

**Seek time dominates** for most disks. Reducing mean seek time is the primary optimization target.

#### Disk Scheduling Algorithms

**Setup**: Disk at cylinder 11, pending requests for cylinders: 1, 36, 16, 34, 9, 12.

| Algorithm | Order of Service | Total Arm Motion | Characteristics |
|---|---|---|---|
| **FCFS** (First-Come, First-Served) | 1, 36, 16, 34, 9, 12 | 10+35+20+18+25+3 = **111 cylinders** | Simple; no optimization; fair but slow |
| **SSF/SSTF** (Shortest Seek First) | 12, 9, 16, 1, 34, 36 | 1+3+7+15+33+2 = **61 cylinders** | Nearly halves arm motion vs. FCFS; **unfair**: requests at extremes starve under heavy load (arm stays near middle) |
| **Elevator / SCAN** (direction bit: UP then DOWN) | 12, 16, 34, 36, 9, 1 | 1+4+18+2+27+8 = **60 cylinders** | Keeps moving in one direction until no more requests that way, then reverses. **Upper bound on total motion = 2x number of cylinders**. Fair; bounded worst case. |
| **C-SCAN** (one-direction variant) | Always scan upward; after highest, jump to lowest pending | Smaller variance in response time | Treats lowest cylinder as adjacent to highest. More uniform wait times. |

**Additional optimizations**:
- If controller provides current sector number under head: for multiple requests on the same cylinder, serve the sector passing under the head next
- Head selection within a cylinder is instantaneous (no arm motion or rotational delay)
- When multiple drives exist, issue seeks to idle drives while current transfer proceeds (overlapped seeks)

#### Error Handling

| Error Type | Cause | Handling |
|---|---|---|
| **Programming error** | Request for nonexistent sector/cylinder/head | Controller rejects; driver reports error |
| **Transient checksum error** | Dust on read head | Retry the operation; usually clears up. If persistent, mark as bad block. |
| **Permanent checksum error** | Physically damaged disk block | Mark as bad block; avoid in future allocations. "Intelligent" controllers auto-substitute spare tracks. |
| **Seek error** | Arm went to wrong cylinder | Recalibrate (move arm to cylinder 0, reset). Hard disk controllers auto-correct; floppy controllers leave it to the driver. |
| **Controller error** | Controller refuses commands / enters bad state | Reset the controller via hardware reset pin. If that fails, print error and give up. |

**Bad block management**:
- Simple approach: create a file containing all bad blocks so allocator never assigns them
- Problem: track-at-a-time backup will try to read bad blocks
- "Intelligent" controllers: reserve spare tracks, transparently remap bad tracks (invisible to driver, but may disrupt elevator algorithm)

#### Track-at-a-Time Caching

**Rationale**: Once the arm reaches a cylinder, reading one sector or an entire track takes almost the same time (seek dominates; reading is one rotation either way).

- Disk drivers can maintain a **secret track-at-a-time cache**, unknown to device-independent software
- If a needed sector is in the cache, no disk transfer needed
- Disadvantage: cache-to-memory transfer uses CPU (programmed loop) rather than DMA
- Modern controllers (8 MB+ cache) do this transparently in hardware, making driver-level caching redundant

### 3.5 Terminal I/O (Sections 3.8.1 -- 3.8.2)

#### Terminal Hardware Taxonomy

```
                    Terminals
                   /    |     \
        Memory-mapped  RS-232  Network
         /       \     /    \       \
   Character   Bit  Glass  Intelligent  X Terminal
   oriented  oriented tty   terminal
```

#### Memory-Mapped Terminals vs. RS-232 Terminals

| Aspect | Memory-Mapped Terminal | RS-232 Terminal |
|---|---|---|
| **Connection** | Hardwired; integral part of the computer | Connected via serial communication line (9 or 25 pin connector) |
| **Display interface** | Video RAM is part of the computer's address space; CPU writes directly to it | Characters sent serially, 1 bit at a time, with start/stop bits |
| **Keyboard interface** | Separate device; parallel or serial port; interrupt on each keystroke delivers key number (not ASCII) | Part of the terminal unit; UART converts between characters and serial bits |
| **Data rate** | Memory speed (bus bandwidth) | 14,400 -- 56,000 bps (slow; ~140 usec per character at 56K) |
| **Character generation** | Video controller reads video RAM, uses character generator ROM (9x14 pixel boxes) | Terminal has its own display circuitry |
| **Keyboard processing** | Driver must convert key numbers to ASCII using tables; can distinguish numpad from top-row digits | Terminal delivers ASCII characters |
| **Coupling** | Keyboard and display are decoupled -- completely independent devices | Keyboard and display are combined in one unit |
| **Where used** | All personal computers (PC consoles) | Older mainframes (banking, airline reservations); remote access via modem |
| **Output method** | Write characters/pixels directly to video RAM | Output character to UART, block until transmitted, repeat on interrupt |
| **Scrolling** | Hardware-assisted: change video controller's start-of-RAM register instead of copying 3840 bytes | Terminal handles internally |

**Video RAM detail (IBM PC character mode)**:
- Each screen character = 2 bytes in RAM: low byte = ASCII code, high byte = attribute (color, blink, reverse video)
- 25 lines x 80 chars = 4000 bytes of video RAM
- Bitmap mode: each pixel individually controlled; 768x1024 color at 24 bits/pixel = 2 MB RAM

#### Canonical vs. Non-Canonical (Raw) Mode

| Aspect | Canonical (Cooked) Mode | Non-Canonical (Raw) Mode |
|---|---|---|
| **POSIX term** | Canonical mode (`ICANON` bit set) | Noncanonical mode (`ICANON` bit cleared) |
| **Data delivery** | Line-at-a-time: driver accumulates and edits, delivers complete corrected lines | Character-at-a-time: driver passes characters immediately without editing |
| **Line editing** | Driver handles ERASE (backspace), KILL (erase line), and other special characters | No line editing by driver; program receives every keystroke |
| **What program sees** | Corrected input only (typos erased before delivery) | Raw sequence of all ASCII codes (including corrections the user typed) |
| **Use case** | Shell, most programs that read lines of input | Screen editors (emacs, vi) that bind arbitrary actions to any key/sequence |
| **Special characters** | EOF, ERASE, KILL, INTR, QUIT, STOP, START, LNEXT all processed | In pure raw mode: all special processing can be disabled. In cbreak-equivalent: INTR, QUIT, START, STOP still work. |
| **MIN/TIME** | N/A (line-delimited) | `MIN` = minimum chars before read returns; `TIME` = timeout. `MIN=1, TIME=0` approximates traditional raw mode. |

#### Terminal Software Concepts

##### Echoing
- PC keyboards display nothing when keys are struck -- **software must echo**
- Complications: program output and echo must coexist on screen; lines > 80 chars must wrap or truncate; tabs must be expanded to correct number of spaces
- The driver must track cursor position accounting for both program output and echoed input

##### Line Editing (Canonical Mode)

| Character | Default | POSIX Name | Function |
|---|---|---|---|
| Backspace | CTRL-H | ERASE | Erase previous character; echo backspace-space-backspace to remove from screen |
| Kill line | CTRL-U | KILL | Erase the entire current line |
| Literal next | CTRL-V | LNEXT | Next character entered literally (escapes special processing) |
| Interrupt | CTRL-C | INTR | Send SIGINT to all processes started from this terminal |
| Quit | CTRL-\\ | QUIT | Send SIGQUIT (force core dump if not caught) |
| End of file | CTRL-D | EOF | Satisfy pending read with whatever is buffered (0 bytes at start of line = EOF) |
| Stop output | CTRL-S | STOP | Freeze screen output (set flag; no output while set) |
| Start output | CTRL-Q | START | Resume screen output |
| Suspend | CTRL-Z | SUSP | Suspend process (ignored by MINIX 3) |
| Redisplay | CTRL-R | REPRINT | Redisplay current input (MINIX extension) |
| Discard output | CTRL-O | DISCARD | Toggle discarding program output (MINIX extension) |
| Carriage return | CTRL-M | CR | End of line (unchangeable) |
| Linefeed | CTRL-J | NL | End of line (unchangeable) |

##### CR/LF Handling
- Internal standard in UNIX: store only LF (linefeed)
- Driver converts CR to LF on input
- On output, ONLCR flag converts LF to CR+LF for the display
- Slow terminals may need filler characters (nulls) after CR or LF to allow mechanical catch-up

##### Character Buffering Strategies

| Strategy | Description | Advantage | Disadvantage |
|---|---|---|---|
| **Central buffer pool** | Shared pool of small buffers (~10 chars each); each terminal's data structure has a pointer to a chain of buffers | Memory-efficient for many terminals; scales well | Linked list management complexity |
| **Dedicated buffer per terminal** | Fixed buffer (~200 chars) in each terminal's data structure | Simpler driver (no linked list management) | Wasteful if many terminals; may be insufficient for heavy type-ahead |

**Recommendation**: Central pool for large timesharing systems (100 terminals, ~5K total is enough). Dedicated buffer for personal computers with 1--2 terminals.

##### Output Software
- **RS-232 terminals**: Output copied to buffers; first character sent; driver blocks; on interrupt, next character sent. Slow, interrupt-driven.
- **Memory-mapped terminals**: Characters extracted from user space and placed directly in video RAM. Special handling for backspace, CR, LF, bell (CTRL-G), tabs. Driver tracks current video RAM position.
- **Scrolling**: Hardware-assisted by changing the video controller's "start of RAM" register rather than copying memory. When controller reaches top of RAM, it wraps around.
- **Escape sequences**: ANSI standard escape sequences for cursor positioning, inserting/deleting text, clearing screen. Driver sets a flag on ESC, accumulates the sequence, then executes it in software.

##### The termios Structure (POSIX)
```c
struct termios {
    tcflag_t c_iflag;    /* input modes (e.g., ICRNL: CR -> NL) */
    tcflag_t c_oflag;    /* output modes (e.g., OPOST, ONLCR: NL -> CR+NL) */
    tcflag_t c_cflag;    /* control modes (8-bit chars, modem hangup) */
    tcflag_t c_lflag;    /* local modes (ECHO, ICANON) */
    speed_t  c_ispeed;   /* input speed */
    speed_t  c_ospeed;   /* output speed */
    cc_t     c_cc[NCCS]; /* control characters + MIN/TIME */
};
```
Accessed via `tcgetattr`/`tcsetattr` (POSIX library functions), implemented in MINIX 3 through the `ioctl` system call.

### 3.6 Key MINIX 3 Design Decisions (from Sections 3.4 -- 3.5)

| Decision | Rationale |
|---|---|
| **Device drivers as separate user-mode processes** | Better modularity and reliability vs. kernel-mode drivers (UNIX). A bug in a driver cannot crash the kernel. ~5--10% performance cost considered acceptable. |
| **Message-passing between layers** | User process -> file system process -> device driver process -> system task (kernel). Forces standard interfaces. Extends naturally to distributed systems. |
| **Strict message hierarchy to prevent deadlock** | Users use `sendrec`; servers use `send`/`sendrec` to drivers; drivers use `send`/`sendrec` to kernel. No circular message dependencies. `notify` (nonblocking) for upstream communication. |
| **Hardware-independent and hardware-dependent code separated** | Each disk type has its own source file + shared `driver.c`/`drvlib.c`. Terminal: `tty.c` (generic) + separate files per device type. Easy adaptation to different hardware. |
| **Single terminal process for all terminal types** | Unlike disk drivers (separate process per type), one terminal process handles all terminal device types (console, keyboard, serial, pseudo-terminals). |
| **Ostrich algorithm for deadlocks** | Same as UNIX. Only implicit shared resources (process table slots, i-node table slots) can deadlock, and no known algorithm handles implicitly shared resources. |

---

## 4. Memory Management

### 4.1 Basic Memory Management (4.1)

Memory management systems fall into two classes: those that move processes between memory and disk (swapping/paging) and those that do not.

#### Monoprogramming without Swapping or Paging

Only one program runs at a time, sharing memory with the OS. Three possible configurations:

```
Configuration (a)      Configuration (b)      Configuration (c)
+----------------+     +----------------+     +----------------+
|                |     | Operating      |     | Device drivers |
| User program   |     | system in ROM  |     | in ROM         |
|                |     +----------------+     +----------------+
+----------------+     |                |     |                |
| Operating      |     | User program   |     | User program   |
| system in RAM  |     |                |     |                |
+----------------+     +----------------+     +----------------+
  Address 0              Address 0            | OS in RAM      |
                                              +----------------+
                                                Address 0
```

| Aspect | Detail |
|---|---|
| **How it works** | One process at a time. User types command, OS copies program from disk to memory, executes it. When finished, OS loads next program, overwriting the first. |
| **When used** | Formerly on mainframes/minicomputers. Today on palmtops, PDAs, embedded systems. Configuration (b) with ROM used on palmtops. Configuration (c) with BIOS ROM used by early PCs (MS-DOS). |
| **Advantage** | Extreme simplicity |
| **Disadvantage** | No multiprogramming; CPU idle during I/O waits |

#### Multiprogramming with Fixed Partitions

Memory is divided into n (possibly unequal) fixed partitions at boot time. Each job is loaded into a partition large enough to hold it.

```
  Separate Queues              Single Queue
  +-------+  800K              800K
  | job   |->| Partition 4 |   | Partition 4 |
  +-------+  700K              700K
  | job   |->| Partition 3 |   | Partition 3 |<--+
  +-------+  400K              400K              |
  | job   |->| Partition 2 |   | Partition 2 |   |  Single
  +-------+  200K              200K              |  input
  | job   |->| Partition 1 |   | Partition 1 |   |  queue
  +-------+  100K              100K              |
             | OS           |   | OS           |<--+
             0                  0
       (a)                      (b)
```

| Aspect | Detail |
|---|---|
| **How it works** | Partitions fixed at system startup. Jobs placed in input queue for smallest partition large enough. |
| **Separate queues problem** | Queue for large partition can be empty while small partition queue is full -- memory wasted. |
| **Single queue approach** | Pick largest job that fits in free partition. Discriminates against small (often interactive) jobs. |
| **Mitigation** | Keep one small partition; or skip rule (job can't be skipped more than k times). |
| **Historical use** | IBM OS/360 MFT (Multiprogramming with Fixed number of Tasks). |
| **Internal fragmentation** | Space within a partition not used by a job is wasted. |

#### Relocation and Protection

Two essential problems with multiprogramming:

**Relocation problem**: Programs are compiled/linked for a specific starting address. When loaded into different partitions, address references must be adjusted.

**Protection problem**: A process must not be able to read/write memory belonging to other processes or the OS.

| Solution | How It Works | Pros | Cons |
|---|---|---|---|
| **Relocation at load time** | Linker includes bitmap of relocatable addresses. Loader adds partition base address to each. (Used by OS/MFT.) | Simple | Does not solve protection. Modified program can still construct arbitrary addresses. |
| **IBM 360 protection keys** | Memory divided into 2-KB blocks with 4-bit protection codes. PSW contains 4-bit key. Hardware traps mismatches. | Protection enforced | Does not solve relocation. |
| **Base and limit registers** | Base register = start of partition. Limit register = length. Every address has base added; checked against limit. | Solves both relocation AND protection simultaneously. No instruction modification needed. | Addition on every memory reference (carry propagation is slow without special circuits). |

```
  Base & Limit Register Operation
  +-----------+
  | CPU       | generates virtual address A
  +-----------+
       |
       v
  +---------------------+
  | A > Limit?          |---YES---> TRAP (protection fault)
  +---------------------+
       | NO
       v
  +---------------------+
  | Physical = A + Base  |
  +---------------------+
       |
       v
    Memory
```

### 4.2 Swapping (4.2)

#### How Swapping Works

With timesharing, not all active processes fit in memory simultaneously. Swapping brings each process in entirely, runs it for a while, then writes it back to disk.

Key properties:
- Partitions are **variable** in number, location, and size (unlike fixed partitions)
- As processes come and go, memory becomes fragmented with holes
- **Memory compaction** can combine all holes into one, but is very expensive (e.g., ~0.5 sec for 1 GB at 2 GB/sec copy rate)
- When processes can grow, extra space may be allocated; stack grows down, data (heap) grows up into a shared gap

```
  Swapping Timeline:

  (a)    (b)    (c)    (d)    (e)    (f)    (g)
  +----+ +----+ +----+ +----+ +----+ +----+ +----+
  |    | |    | |    | |    | |    | | D  | | D  |
  |    | |    | | C  | | C  | | C  | | C  | | C  |
  |    | | B  | | B  | | B  | |    | |    | | A  |
  | A  | | A  | | A  | |    | |    | |    | |    |
  | OS | | OS | | OS | | OS | | OS | | OS | | OS |
  +----+ +----+ +----+ +----+ +----+ +----+ +----+

  A in   B,C    A out  B out  D in   A back
         created               in
```

#### Memory Management with Bitmaps

Memory is divided into fixed-size **allocation units**. A bitmap tracks each unit: 0 = free, 1 = occupied.

```
  Memory:
  | A  A  A  A  A  .  .  .  B  B  B  B  B  B  B  B  .  .  C  C  C  C  C  C  D  D  D  .  .  .  .  . |
  0              5        8                       16 18  20                   26       29            32

  Bitmap:
  1 1 1 1 1 0 0 0  1 1 1 1 1 1 1 1  1 1 0 0 1 1 1 1  1 1 1 1 1 0 0 0
```

| Aspect | Detail |
|---|---|
| **Allocation unit size tradeoff** | Small unit = large bitmap but less wasted space. Large unit = small bitmap but more internal fragmentation. |
| **Space overhead** | With 4-byte units: 1 bit per 32 bits of memory = 1/33 of memory (~3%). |
| **Advantage** | Simple. Fixed size regardless of number of processes. |
| **Disadvantage** | Finding k consecutive free units requires searching for a run of k zeros, which is slow (runs may straddle word boundaries). |

#### Memory Management with Linked Lists

A linked list tracks allocated and free segments. Each entry: type (Process/Hole), start address, length, pointer to next.

```
  Linked List for memory above:
  P 0 5 -> H 5 3 -> P 8 6 -> P 14 4 -> H 18 2 -> P 20 6 -> P 26 3 -> H 29 3 -> X
```

**Coalescing on process termination** -- four cases when process X terminates:

| Before | After | Action |
|---|---|---|
| `[A] [X] [B]` | `[A] [hole] [B]` | Replace P with H |
| `[A] [X] [hole]` | `[A] [merged hole]` | Merge X and following hole (list shrinks by 1) |
| `[hole] [X] [B]` | `[merged hole] [B]` | Merge preceding hole and X (list shrinks by 1) |
| `[hole] [X] [hole]` | `[single merged hole]` | Merge all three (list shrinks by 2) |

#### Allocation Algorithms Comparison

| Algorithm | How It Works | Speed | Memory Utilization | Notes |
|---|---|---|---|---|
| **First Fit** | Scan list from start, take first hole big enough | Fast (minimal search) | Good (generates large holes on average) | Most commonly used |
| **Next Fit** | Like first fit, but resume search from where last left off | Fast | Slightly worse than first fit (Bays, 1977) | Avoids repeated scanning of start of list |
| **Best Fit** | Search entire list, take smallest adequate hole | Slow (must scan entire list) | Worse than first fit -- creates many tiny useless holes | Counter-intuitive result |
| **Worst Fit** | Always take largest available hole, so leftover is still useful | Slow (must scan entire list) | Poor (simulation shows it is not a good idea) | Theoretically appealing but fails in practice |
| **Quick Fit** | Separate lists for common hole sizes (e.g., 4K, 8K, 12K lists) | Very fast allocation | Good for allocation; poor for deallocation (finding neighbors for merging is expensive) | Without merging, memory fragments rapidly |

**Optimization**: Maintain separate lists for processes and holes. Holes can be self-describing (first word = size, second word = pointer to next hole) eliminating need for separate node structures.

### 4.3 Virtual Memory (4.3)

#### What Virtual Memory Is and Why It Exists

**Problem**: Programs that are too large to fit in physical memory. Before virtual memory, programmers had to manually split programs into overlays -- tedious and error-prone.

**Solution**: Virtual memory (Fotheringham, 1961). The OS keeps currently-used parts of a program in main memory, the rest on disk. The combined size of program + data + stack may exceed physical memory. Pieces are transparently swapped between disk and memory as needed.

**Key benefit**: Works with multiprogramming -- while one process waits for its pages to load (I/O), the CPU runs another process.

#### Paging -- How It Works

Programs generate **virtual addresses** that form the **virtual address space**. These go to the **MMU (Memory Management Unit)** which maps them to **physical addresses**.

```
  +----------+     +--------+     +----------+
  |   CPU    |---->|  MMU   |---->|  Memory  |
  +----------+     +--------+     +----------+
   Virtual addr     Maps to        Physical addr
                    physical

  Also on bus: Disk controller
```

The virtual address space is divided into fixed-size **pages**. Physical memory is divided into **page frames** of the same size. The MMU uses a **page table** to map virtual pages to physical page frames.

```
  Example: 16-bit virtual addresses, 32 KB physical memory, 4 KB pages
           = 16 virtual pages, 8 page frames

  Virtual         Page    Physical
  Address Space   Table   Memory
  +-----------+          +-----------+
  |60K-64K  X |          |28K-32K  7 | Frame 7
  |56K-60K  X |          |24K-28K  6 | Frame 6
  |52K-56K  X |          |20K-24K  5 | Frame 5
  |48K-52K  X |          |16K-20K  4 | Frame 4
  |44K-48K  7 |--------->|12K-16K  3 | Frame 3
  |40K-44K  X |          | 8K-12K  2 | Frame 2
  |36K-40K  5 |--------->| 4K-8K   1 | Frame 1
  |32K-36K  X |          | 0K-4K   0 | Frame 0
  |28K-32K  X |          +-----------+
  |24K-28K  X |
  |20K-24K  3 |--------->Frame 3
  |16K-20K  4 |--------->Frame 4
  |12K-16K  0 |--------->Frame 0
  | 8K-12K  6 |--------->Frame 6
  | 4K-8K   1 |--------->Frame 1
  | 0K-4K   2 |--------->Frame 2
  +-----------+

  X = not mapped (not in physical memory)
```

**Page fault**: When a program accesses an unmapped page, the MMU traps to the OS. The OS picks a little-used page frame, writes its contents back to disk (if modified), loads the needed page into that frame, updates the page table, and restarts the instruction.

#### MMU Address Translation -- Step-by-Step

Given: 16-bit virtual address, 4-KB pages (12-bit offset), 4-bit page number.

```
  Virtual address 8196 = 0010 000000000100 in binary

  Step 1: Split the virtual address
  +--------+------------------+
  | Page#  |     Offset       |
  | 4 bits |    12 bits       |
  +--------+------------------+
  | 0010   | 000000000100     |
  | = 2    | = 4              |
  +--------+------------------+

  Step 2: Index into page table with page number (2)
          Page table[2] = page frame 6, present/absent = 1

  Step 3: If present/absent = 0 --> page fault (trap to OS)
          If present/absent = 1 --> continue

  Step 4: Construct physical address
  +------------+------------------+
  | Frame#     |     Offset       |
  | 3 bits     |    12 bits       |
  +------------+------------------+
  | 110        | 000000000100     |
  | = 6        | = 4              |
  +------------+------------------+
  Physical address = 6 * 4096 + 4 = 24576 + 4 = 24580
```

#### Page Table Structure

##### Page Table Entry Fields

```
  +--------------------+---+---+---+----------+----+
  | Page frame number  | C | M | R | Protect  | P  |
  +--------------------+---+---+---+----------+----+
  
  P = Present/Absent bit (1 = in memory, 0 = page fault)
  Protect = Protection bits (R/W/X permissions)
  R = Referenced bit (set by hardware on any access)
  M = Modified bit ("dirty bit", set by hardware on write)
  C = Caching disabled (for memory-mapped I/O)
```

| Field | Purpose |
|---|---|
| **Page frame number** | The physical frame this virtual page maps to |
| **Present/Absent (P)** | 1 = valid mapping; 0 = causes page fault on access |
| **Protection** | Read/write/execute permissions. Simplest: 1 bit (RO vs RW). Better: 3 bits (R, W, X independently) |
| **Modified (M)** | Dirty bit. If set, page must be written to disk before eviction. If clean, can simply be discarded. |
| **Referenced (R)** | Set on any access. Used by page replacement algorithms. Periodically cleared by OS. |
| **Caching disabled (C)** | Prevents stale cached reads for memory-mapped device registers |

Note: Disk address of a paged-out page is NOT stored in the page table -- it is in OS software tables. The page table holds only what hardware needs.

##### Single-Level Page Table

A simple array of entries indexed by virtual page number. Stored in hardware registers or in memory (pointed to by a single register).

| Approach | Pros | Cons |
|---|---|---|
| All in hardware registers | No memory references during mapping; straightforward | Expensive if large; full page table must load at every context switch |
| All in main memory | Only one register (page table base) to reload on context switch | One or more extra memory references per instruction for page table lookup |

##### Multi-Level Page Tables

Avoids keeping huge page tables in memory. Only the parts actually needed are allocated.

```
  32-bit virtual address, two-level:
  +----------+----------+----------+
  |   PT1    |   PT2    |  Offset  |
  | 10 bits  | 10 bits  | 12 bits  |
  +----------+----------+----------+
       |           |          |
       v           v          v
  Top-level    2nd-level   Byte within
  page table   page table  page (4 KB)
  (1024 entries)(1024 entries)
```

**Example**: Process uses 12 MB -- bottom 4 MB (text), next 4 MB (data), top 4 MB (stack).

Only 4 page tables needed: 1 top-level + 3 second-level. The remaining 1021 entries in the top-level table have present/absent = 0.

**Address translation for 0x00403004**:
1. PT1 = 1 --> index into top-level table --> pointer to 2nd-level table for 4M-8M
2. PT2 = 3 --> index into 2nd-level table --> page frame number
3. Offset = 4 --> byte 4 within that page frame

Can extend to 3 or 4 levels, but >2 levels rarely worth the added complexity.

##### Inverted Page Tables

For 64-bit address spaces, a traditional page table would need 2^52 entries (with 4-KB pages) -- over 30 million gigabytes. Impractical.

**Solution**: One entry per physical page frame (not per virtual page).

| Aspect | Traditional Page Table | Inverted Page Table |
|---|---|---|
| **Indexed by** | Virtual page number | Hash of virtual page |
| **Size** | Proportional to virtual address space | Proportional to physical memory |
| **Example** | 2^52 entries for 64-bit/4KB | 65,536 entries for 256 MB/4KB |
| **Lookup speed** | O(1) -- direct index | Must search (hash chain) |
| **TLB miss cost** | Low -- direct index into table | Higher -- hash + chain traversal |

```
  Inverted Page Table with Hash:

  Virtual page ---> Hash function ---> Hash table
                                         |
                                         v
                                    +--------+--------+
                                    | Virt pg| Frame  |--> chain
                                    +--------+--------+
                                         |
                                    Matches? -> physical address
                                    No match -> follow chain
```

Relies heavily on TLB for performance. On TLB hit, translation is fast. On TLB miss, software searches the hash chain.

#### TLB -- Translation Lookaside Buffer

The TLB is a small, fast, fully-associative hardware cache inside the MMU. It holds recently-used page table entries.

```
  TLB Structure (example with 8 entries):
  +-------+----------+----------+----------+----------+
  | Valid | Virt Page | Modified | Protect  | Pg Frame |
  +-------+----------+----------+----------+----------+
  |   1   |    140   |    1     |   RW     |    31    |
  |   1   |     20   |    0     |   R X    |    38    |
  |   1   |    130   |    1     |   RW     |    29    |
  |   1   |    129   |    1     |   RW     |    62    |
  |   1   |     19   |    0     |   R X    |    50    |
  |   1   |     21   |    0     |   R X    |    45    |
  |   1   |    860   |    1     |   RW     |    14    |
  |   1   |    861   |    1     |   RW     |    75    |
  +-------+----------+----------+----------+----------+
```

**Why it matters**: Without TLB, every memory reference requires one or more extra memory accesses to the page table. This can reduce performance by 2/3. The TLB exploits **locality of reference** -- programs tend to reference a small number of pages repeatedly.

##### TLB Operation

```
  Virtual address arrives
        |
        v
  +------------------+
  | Compare virtual   |
  | page number with  |  (all entries checked
  | ALL TLB entries   |   simultaneously -- parallel)
  | simultaneously    |
  +------------------+
        |
   +----+----+
   |         |
  HIT       MISS
   |         |
   v         v
  Check    Do ordinary page
  protection  table lookup
  bits     |
   |       v
   |    Evict one TLB entry
   |    (copy modified bit back
   |     to page table in memory)
   |       |
   |       v
   |    Load new entry from
   |    page table into TLB
   |       |
   +---+---+
       |
       v
  Page frame from TLB entry
  + offset = physical address
```

**TLB miss handling**: Two approaches:

| Approach | How It Works | Used By |
|---|---|---|
| **Hardware-managed** | MMU walks page table automatically on TLB miss | x86, older CISC machines |
| **Software-managed** | TLB miss generates trap; OS finds page, loads TLB entry, restarts instruction | SPARC, MIPS, HP PA, PowerPC (RISC machines) |

Software TLB management frees up chip area for caches. With 64+ TLB entries, performance is acceptable. Optimizations include:
- **Preloading**: When switching to a server process, preload its code/data/stack pages into TLB
- **Software TLB cache**: A large (~4 KB) memory cache of TLB entries in a page kept pinned in TLB, reducing recursive TLB misses

### 4.4 Page Replacement Algorithms (4.4)

When a page fault occurs and all page frames are full, the OS must choose a victim page to evict. If the victim is dirty (modified), it must be written to disk first. If clean, it can simply be overwritten.

#### The Optimal Algorithm

**Evict the page that will not be used for the longest time in the future.**

- Provably optimal -- minimizes total page faults
- **Impossible to implement** in practice (requires knowledge of future references)
- Used as a benchmark: run program on simulator, record references, then use the trace for optimal replacement on second run
- Useful only for evaluating other algorithms (e.g., "algorithm X is 1% worse than optimal")

#### NRU (Not Recently Used)

Uses R (referenced) and M (modified) hardware bits per page.

**Operation**:
1. On process start: set all R = 0, M = 0
2. Periodically (each clock interrupt): clear all R bits
3. On page fault: classify all pages into four classes based on R and M:

| Class | R | M | Meaning |
|---|---|---|---|
| 0 | 0 | 0 | Not referenced, not modified |
| 1 | 0 | 1 | Not referenced, modified (R was cleared by clock, M persists) |
| 2 | 1 | 0 | Referenced, not modified |
| 3 | 1 | 1 | Referenced, modified |

4. Remove a random page from the lowest-numbered non-empty class.

**Key insight**: Better to evict a dirty page unused for one clock tick (~20 ms) than a clean page in heavy use.

#### FIFO (First-In, First-Out)

**Evict the oldest page in memory** (the one that has been resident the longest).

- OS maintains a list of pages sorted by arrival time
- On page fault: remove page at head, insert new page at tail
- **Problem**: The oldest page might be heavily used (e.g., a main loop page loaded at startup)
- Rarely used in pure form

#### Second Chance

A modification of FIFO that checks the R bit before evicting.

```
  On page fault:
  1. Look at oldest page (head of FIFO list)
  2. If R = 0: evict it (old and unused)
  3. If R = 1: clear R, move page to tail of list
     with current time as new "load time", continue search
  4. Repeat until a page with R = 0 is found
```

- If all pages have R = 1, degenerates to pure FIFO (goes through entire list, clearing all R bits, then evicts the original head)
- Always terminates

#### Clock

Same algorithm as Second Chance, but more efficient implementation using a circular list.

```
       A
      / \
     L   B
     |   |
     K   C      <-- Hand points to oldest page
     |   |
     J   D
     |   |
      I-H-G-F-E

  On page fault:
  - Examine page at hand
  - R = 0: evict, insert new page, advance hand
  - R = 1: clear R, advance hand, repeat
```

- Avoids the overhead of constantly moving pages around a linked list
- Same page selection as Second Chance, just a better data structure

#### LRU (Least Recently Used)

**Evict the page that has been unused for the longest time.**

Based on the observation that recently-used pages will likely be used again soon (temporal locality).

**Hardware implementations** (theoretically possible but expensive):

1. **64-bit counter**: Increment after each instruction. Store counter value in page table entry on every memory reference. On fault, evict page with lowest counter.

2. **n x n bit matrix**: For n page frames, maintain an n x n matrix. When frame k is referenced: set row k to all 1s, then set column k to all 0s. The row with lowest binary value is the LRU page.

**Problem**: Both require special hardware that few machines have. Updating on every memory reference is very expensive.

#### Aging (Software LRU Simulation)

Also called NFU (Not Frequently Used) with a modification.

**Operation at each clock tick**:
1. Shift each page's counter right by 1 bit
2. Add the page's R bit to the leftmost bit position

```
  Example: 6 pages, 5 clock ticks, 8-bit counters

  R bits per tick:  1,0,1,0,1,1  1,1,0,0,1,0  1,1,0,1,0,1  1,0,0,0,1,0  0,1,1,0,0,0

  Page | Tick 0   | Tick 1   | Tick 2   | Tick 3   | Tick 4
  -----|----------|----------|----------|----------|----------
    0  | 10000000 | 11000000 | 11100000 | 11110000 | 01111000
    1  | 00000000 | 10000000 | 11000000 | 01100000 | 10110000
    2  | 10000000 | 01000000 | 00100000 | 00010000 | 10001000
    3  | 00000000 | 00000000 | 10000000 | 01000000 | 00100000
    4  | 10000000 | 11000000 | 01100000 | 10110000 | 01011000
    5  | 10000000 | 01000000 | 10100000 | 01010000 | 00101000
```

On page fault, evict the page with the lowest counter value.

**Differences from true LRU**:
1. Cannot distinguish the order of references within a single clock interval (only 1 bit of information per interval)
2. Finite counter width (typically 8 bits). After 8 ticks of no reference, pages all look equally old. In practice, 8 bits (~160 ms at 20 ms/tick) is sufficient.

#### Page Replacement Algorithm Comparison Table

| Algorithm | Description | Performance | Overhead | Notes |
|---|---|---|---|---|
| **Optimal** | Evict page used farthest in future | Best possible | N/A | Unrealizable; benchmark only |
| **NRU** | 4 classes from R,M bits; evict from lowest class | Adequate (crude approximation) | Very low | Easy to understand and implement |
| **FIFO** | Evict oldest page in memory | Poor (may evict heavily used pages) | Very low | Rarely used alone |
| **Second Chance** | FIFO + check R bit; give R=1 pages another chance | Better than FIFO | Low | Degenerates to FIFO if all R=1 |
| **Clock** | Second Chance on circular list | Same as Second Chance | Low (no list rearrangement) | Most practical FIFO variant |
| **LRU** | Evict page unused for longest time | Excellent (close to optimal) | Very high (special hardware needed) | Theoretically realizable but rarely implemented exactly |
| **Aging** | Software LRU approximation via shifted R-bit counters | Good (close to LRU) | Moderate (counter updates each clock tick) | Practical; 8-bit counters usually sufficient |

### 4.5 Design Issues for Paging Systems (4.5)

#### Working Set Model

**Demand paging**: Pages loaded only on fault (not in advance). Process starts with zero pages in memory.

**Locality of reference**: During any execution phase, a process references only a small fraction of its pages.

**Working set** w(k, t): The set of pages used by the k most recent memory references at time t. Properties:
- Monotonically nondecreasing as k grows
- Rises rapidly at first, then slowly (asymptotic)
- Changes slowly over time

```
  Working Set Size vs. k

  w(k,t)
    |        ___________________________
    |       /
    |      /
    |     /
    |    /
    |   /
    |  /
    | /
    |/
    +---------------------------------> k
    Few recent       Many recent
    references       references
```

**Thrashing**: When a process's working set exceeds available memory, it faults on nearly every instruction. At one or two instructions per 10 ms disk access, execution takes "ages."

**Prepaging**: Before letting a process run, load its working set (estimated from when it last ran). Greatly reduces initial page fault storm.

**Working set tracking**: Use the aging algorithm -- any page with a 1 in the top n bits of its counter is in the working set. Parameter n determined experimentally.

**WSClock**: Improvement to clock algorithm -- when the hand points to a page with R=0, check if it is in the process's working set. If so, spare it.

#### Local vs. Global Allocation

| Aspect | Local Allocation | Global Allocation |
|---|---|---|
| **What it means** | Replace only pages belonging to the faulting process | Replace any page from any process |
| **Frame assignment** | Fixed fraction per process | Dynamic; varies over time |
| **Working set grows** | Thrashing (even if free frames exist elsewhere) | Can accommodate growth by taking frames from other processes |
| **Working set shrinks** | Wastes memory (frames sit unused) | Freed frames available to other processes |
| **Overall** | Simpler but less efficient | Generally works better |

**PFF (Page Fault Frequency)** algorithm for global allocation:
- Monitor each process's fault rate
- If rate > threshold A: allocate more frames to that process
- If rate < threshold B: take frames away from that process
- If total demand exceeds supply: swap out an entire process (load control)

```
  Page fault
  rate
    |
    |  \ 
    |   \     A (too many faults - give more frames)
    |....\...........................................
    |     \
    |      \
    |       \_____
    |              \
    |...............\....... B (too few faults - take frames away)
    |                \_____
    +-------------------------------------> 
       Number of page frames assigned
```

#### Page Size Tradeoffs

| Factor | Small Pages | Large Pages |
|---|---|---|
| **Internal fragmentation** | Less waste (avg p/2 per segment) | More waste |
| **Memory utilization** | Better -- only needed portions loaded | Worse -- more unused code/data loaded |
| **Page table size** | Larger (more entries: se/p) | Smaller |
| **Disk transfer efficiency** | Poor -- seek + rotational latency dominates; many transfers | Good -- fewer transfers; amortize seek time |
| **TLB coverage** | Less memory covered per TLB entry | More memory covered per TLB entry |
| **Context switch cost** | Higher (if page table loaded into registers) | Lower |

**Optimal page size formula** (minimizing fragmentation + page table overhead):

```
  p_optimal = sqrt(2 * s * e)

  where: s = average process size
         e = bytes per page table entry

  Example: s = 1 MB, e = 8 bytes --> p = sqrt(2 * 1048576 * 8) = 4096 bytes = 4 KB
```

Typical values: 512 bytes to 1 MB historically; 4 KB or 8 KB most common today.

#### Virtual Memory Interface

Normally virtual memory is transparent to programmers. But some advanced systems expose control:

| Use Case | How It Works |
|---|---|
| **Shared memory** | Processes name memory regions and map the same pages; enables high-bandwidth IPC |
| **Zero-copy message passing** | Sender unmaps page(s) containing message; receiver maps them in. Only page names copied, not data. |
| **Distributed shared memory** | Processes on different machines share pages over a network. Page fault handler fetches page from remote machine. |

### 4.6 Segmentation (4.6)

#### What Segmentation Is

Virtual memory so far has been one-dimensional (addresses 0 to max). Segmentation provides **multiple independent address spaces** called **segments**.

Each segment:
- Is a linear sequence of addresses from 0 to some maximum
- Has its own length (can vary, can change during execution)
- Represents a logical entity (a procedure, an array, a stack, a symbol table)
- Can grow/shrink independently of other segments

An address in segmented memory is **two-part**: (segment number, offset within segment).

```
  One-dimensional memory problem:

  +-------------------+
  | Call stack         |  <-- grows down
  |   (free space)    |
  | Parse tree        |  <-- grows up, may collide
  | Constant table    |  <-- grows up
  | Source text       |  <-- grows up
  | Symbol table      |  <-- FULL, bumps into source text!
  +-------------------+

  Segmented memory solution:

  Segment 0   Segment 1   Segment 2   Segment 3   Segment 4
  +--------+  +--------+  +--------+  +--------+  +--------+
  | Symbol |  | Source  |  |Constants| | Parse  |  | Call   |
  | table  |  | text   |  |        |  | tree   |  | stack  |
  | 20K    |  | 12K    |  | 4K     |  | 16K    |  | 12K    |
  | (can   |  | (can   |  | (can   |  | (can   |  | (can   |
  |  grow) |  |  grow) |  |  grow) |  |  grow) |  |  grow) |
  +--------+  +--------+  +--------+  +--------+  +--------+
  Each segment grows independently -- no collisions
```

**Advantages of segmentation**:
- Growing/shrinking tables don't interfere with each other
- Simplifies linking (procedure in segment n has entry point at address (n, 0))
- Facilitates sharing (shared library in one segment, mapped by multiple processes)
- Enables per-segment protection (code = execute-only, data = read/write, etc.)

#### Paging vs. Segmentation Comparison

| Consideration | Paging | Segmentation |
|---|---|---|
| Programmer aware? | No (transparent) | Yes (uses segment numbers) |
| Number of linear address spaces | 1 | Many |
| Total address space > physical memory? | Yes | Yes |
| Procedures/data distinguished and separately protected? | No | Yes |
| Fluctuating table sizes accommodated easily? | No | Yes |
| Sharing between users facilitated? | No (can simulate) | Yes |
| Why invented? | To get a large linear address space without buying more physical memory | To break programs into logically independent address spaces; aid sharing and protection |

**External fragmentation**: Segments have variable sizes, so memory becomes checkered with holes over time (checkerboarding). Requires compaction. Pages, being fixed-size, avoid this problem.

#### Segmentation with Paging: The Intel Pentium

The Pentium supports pure segmentation, pure paging, or **both combined**. Most modern OSes (Windows, Linux) use it as pure paging (one segment covering all 4 GB). OS/2 was the only OS to use the full segmented + paged model.

##### Pentium Descriptor Tables

| Table | Scope | Purpose |
|---|---|---|
| **LDT** (Local Descriptor Table) | Per-process | Describes segments local to the program (code, data, stack) |
| **GDT** (Global Descriptor Table) | System-wide (one copy) | Describes system segments (OS itself) |

##### Pentium Selector (16 bits)

```
  +-------------+---+----+
  |   Index     | T | RPL|
  |  13 bits    |1b | 2b |
  +-------------+---+----+
  
  Index: entry number in LDT or GDT (0-8191)
  T: 0 = GDT, 1 = LDT
  RPL: Requested Privilege Level (0-3)
  
  Descriptor 0 is forbidden (trap if used).
```

##### Pentium Segment Descriptor (8 bytes)

```
  +----------+---+-----+---+------+-----------+
  |Base 24-31| G |D/B|0| Limit  | P|DPL|S|Type|Base 16-23|
  +----------+---+-----+---+------+-----------+
  |       Base 0-15        |    Limit 0-15     |
  +------------------------+-------------------+
  
  Base (32 bits total, split across descriptor): segment start address
  Limit (20 bits): segment size
  G (Granularity): 0 = limit in bytes (max 1 MB), 1 = limit in pages (max 4 GB)
  P (Present): 0 = segment paged out, 1 = in memory
  DPL: Descriptor Privilege Level (0-3)
  S: 0 = system segment, 1 = application segment
  Type: segment type and protection (code/data, read/write/execute)
```

##### Pentium Address Translation (Full Path)

```
  STEP 1: Selector --> Descriptor
  
  Program uses (selector, offset) pair.
  Selector loaded in segment register (CS, DS, etc.)
  Selector's index field + LDT/GDT bit --> find descriptor.
  
  STEP 2: Descriptor + Offset --> Linear Address
  
  +----------+     +------------+
  | Selector |---->| Descriptor |
  +----------+     +------------+
                    | Base addr  |
  + Offset          | Limit      |
  |                 +------------+
  |                      |
  v                      v
  Check: offset <= limit? (else trap)
  Linear Address = Base + Offset (32-bit)
  
  STEP 3 (if paging disabled): Linear Address = Physical Address
  
  STEP 3 (if paging enabled): Linear Address --> Page Tables --> Physical Address
  
  +----------+----------+----------+
  |   Dir    |   Page   |  Offset  |
  | 10 bits  | 10 bits  | 12 bits  |
  +----------+----------+----------+
       |           |          |
       v           v          v
  Page          Page       Byte
  Directory     Table      in frame
  (1024         (1024
   entries)      entries)
  
  Dir --> entry in Page Directory --> points to Page Table
  Page --> entry in Page Table --> Page Frame number
  Offset --> byte within Page Frame
  
  Physical Address = Page Frame base + Offset
```

**Complete Pentium virtual address translation**:

```
  Selector : Offset
       |         |
       v         |
  LDT/GDT       |
  lookup         |
       |         |
       v         v
  Descriptor + Offset
       |
       v
  Linear Address (32-bit)
       |
       +-- Paging disabled? --> Physical Address
       |
       +-- Paging enabled?
              |
              v
         +----+----+-------+
         | Dir|Page|Offset |
         +----+----+-------+
           |     |      |
           v     v      v
         Page  Page   Byte
         Dir   Table  in frame
           |     |      |
           +--+--+------+
              |
              v
         Physical Address
```

##### Pentium Protection Levels

```
         +-------------------+
         |  Level 3: User    |
         |  programs         |
         +---+----------+----+
             |  Level 2: |
             |  Shared   |
             |  libraries|
             +--+-----+--+
                |Lev 1|
                |Sys  |
                |calls|
                +-+-+-+
                  |0|  <-- Kernel (I/O, memory mgmt)
                  +-+
```

| Level | Typical Use | Access Rules |
|---|---|---|
| 0 | Kernel (I/O, memory management) | Most privileged; full access |
| 1 | System call handlers | Can access level 0 only through call gates |
| 2 | Shared libraries | Can access levels 0-1 only through call gates |
| 3 | User programs | Least privileged; can read higher-level data, call via gates |

**Call gates**: Inter-level procedure calls must go through designated entry points (call gates), not arbitrary addresses. Traps and interrupts use a similar gate mechanism.

### 4.7 MINIX 3 Design Decisions (4.7-4.8 Summary)

Key design decisions in the MINIX 3 process manager (PM):

| Decision | Rationale |
|---|---|
| **No paging** | Simplicity (teaching OS); original 8088 had no MMU; portability to MMU-less hardware; modern embedded systems don't need it |
| **No swapping** (by default) | Modern PCs have abundant memory. Swapping code exists but is dormant. |
| **First-fit allocation** | PM maintains a sorted hole list, searched with first fit for fork and exec |
| **Processes never move or resize** | Once placed in memory, a process stays at that address for its entire execution. No compaction. |
| **PM runs in user space** | Not in the kernel. Communicates with kernel via messages. Separation of policy (PM decides placement) and mechanism (kernel sets memory maps). |
| **Combined or separate I&D space** | Combined: text+data+stack in one block. Separate (default): enables shared text segments -- on fork, only data+stack copied; on exec, text shared if another process already has it loaded. |
| **Memory layout per process** | Text, data (including BSS zeroed), gap (for growth), stack. Total allocation specified in executable header. |
| **fork + exec optimization** | Old memory released before new memory allocated, allowing child to reuse same space and avoid holes. Error check done before release. |

---

## 5. File Systems

### 5.1 Files (Section 5.1)

#### File Naming Conventions

- All current OSes allow strings of one to eight or more letters as file names; many support up to **255 characters**
- **Case sensitivity**: UNIX distinguishes upper/lower case (maria, Maria, MARIA are three different files); MS-DOS does not; Windows preserves case but is case-insensitive
- **Two-part names** separated by a period are common: the part after the period is the **file extension**
- In UNIX, extensions are **conventions only** -- not enforced by the OS
- In Windows, extensions are **registered with the OS** and determine which program opens the file

| Extension | Meaning |
|-----------|---------|
| .bak | Backup file |
| .c | C source program |
| .gif | GIF image |
| .html | HTML document |
| .iso | ISO image of a CD-ROM |
| .jpg | JPEG-encoded still picture |
| .mp3 | MPEG layer 3 audio |
| .mpg | MPEG-encoded movie |
| .o | Object file (compiler output, not yet linked) |
| .pdf | Portable Document Format |
| .ps | PostScript file |
| .tex | TEX formatting input |
| .txt | General text file |
| .zip | Compressed archive |

#### File Structure Models

| Model | Description | Unit of I/O | Example Systems | Key Property |
|-------|-------------|-------------|-----------------|--------------|
| **Byte sequence** | Unstructured sequence of bytes; OS does not know or care what is in the file | Arbitrary byte ranges | UNIX, Windows | Maximum flexibility; meaning imposed by user programs |
| **Record sequence** | Sequence of fixed-length records, each with internal structure | One record per read/write | Historical mainframes (80-column card images) | Read returns one record; write overwrites/appends one record |
| **Tree** | Tree of records (not necessarily same length), each with a key field in a fixed position; sorted on key | Record by key lookup | Large mainframe commercial data processing | Can get record by specific key; OS decides where to place new records |

#### File Types

| File Type | Description |
|-----------|-------------|
| **Regular files** | Contain user information; either ASCII files (lines of text) or binary files (internal structure known to programs that use them) |
| **Directories** | System files for maintaining the structure of the file system |
| **Character special files** | Related to I/O; model serial I/O devices (terminals, printers, networks) |
| **Block special files** | Used to model disks |

**Regular files sub-types**:
- **ASCII files**: Lines of text terminated by newline (UNIX), carriage return (some systems), or both (Windows). Advantage: can be displayed, printed, edited with any text editor; easy to pipe between programs.
- **Binary files**: Have internal structure known to programs (e.g., executable files with header/text/data/relocation/symbol-table sections; archives with module headers).

#### Sequential vs. Random Access

| Property | Sequential Access | Random Access |
|----------|-------------------|---------------|
| **Read pattern** | Bytes/records read in order from beginning | Bytes/records read in any order |
| **Positioning** | Rewind to re-read from start | Seek to any position, then read/write |
| **Historical medium** | Magnetic tape | Disk |
| **Methods to specify position** | N/A (always next) | (1) Give position in every read call; (2) Use seek to set current position, then read sequentially |
| **Modern status** | All modern OS files are automatically random access | Default -- no distinction made at creation time |

#### File Attributes -- Complete List

| Attribute | Meaning |
|-----------|---------|
| **Protection** | Who can access the file and in what way |
| **Password** | Password needed to access the file |
| **Creator** | ID of the person who created the file |
| **Owner** | Current owner |
| **Read-only flag** | 0 for read/write; 1 for read only |
| **Hidden flag** | 0 for normal; 1 for do not display in listings |
| **System flag** | 0 for normal files; 1 for system file |
| **Archive flag** | 0 for has been backed up; 1 for needs to be backed up |
| **ASCII/binary flag** | 0 for ASCII file; 1 for binary file |
| **Random access flag** | 0 for sequential access only; 1 for random access |
| **Temporary flag** | 0 for normal; 1 for delete file on process exit |
| **Lock flags** | 0 for unlocked; nonzero for locked |
| **Record length** | Number of bytes in a record |
| **Key position** | Offset of the key within each record |
| **Key length** | Number of bytes in the key field |
| **Creation time** | Date and time the file was created |
| **Time of last access** | Date and time the file was last accessed |
| **Time of last change** | Date and time the file was last changed |
| **Current size** | Number of bytes in the file |
| **Maximum size** | Number of bytes the file may grow to |

#### File Operations -- Complete Catalog

| # | Operation | Description |
|---|-----------|-------------|
| 1 | **Create** | File is created with no data. Announces the file is coming and sets some attributes. |
| 2 | **Delete** | File is deleted to free up disk space. |
| 3 | **Open** | Fetch attributes and disk addresses into main memory for rapid access on later calls. |
| 4 | **Close** | Free up internal table space; forces writing of the file's last block even if not full. Many systems impose a maximum number of open files. |
| 5 | **Read** | Data read from file, usually from the current position. Caller specifies amount needed and provides a buffer. |
| 6 | **Write** | Data written to file, usually at current position. If at end, file grows; if in middle, existing data overwritten. |
| 7 | **Append** | Restricted form of write -- can only add data to end of file. |
| 8 | **Seek** | Repositions the file pointer to a specific place in the file for random access. |
| 9 | **Get attributes** | Read file attributes (e.g., modification times for make). |
| 10 | **Set attributes** | Change user-settable attributes (e.g., protection mode, flags). |
| 11 | **Rename** | Change the name of an existing file. (Can also be done by copy + delete.) |
| 12 | **Lock** | Lock a file or part of a file to prevent multiple simultaneous access by different processes. |

### 5.2 Directories (Section 5.2)

#### Directory Structures

| Structure | Description | Advantages | Disadvantages |
|-----------|-------------|------------|---------------|
| **Single-level (flat)** | One directory containing all files for all users | Simple | Name conflicts between users; not used on multiuser systems |
| **Two-level** | One directory per user, all under a root directory | Eliminates name conflicts between users | Users cannot group their own files into subgroups |
| **Hierarchical (tree)** | Arbitrary tree of directories per user; each user can create subdirectories | Powerful structuring tool; files grouped in natural ways | More complex to manage |

- A **directory entry** contains either (a) the file name + attributes + disk addresses, or (b) the file name + pointer to another data structure (e.g., i-node) holding attributes and addresses.
- **Shared files**: Hard links (multiple directory entries point to same i-node; link count tracked); Symbolic links (a special file containing the path to another file; works across file systems; becomes orphan if target deleted/renamed).

#### Absolute vs. Relative Paths

| Property | Absolute Path | Relative Path |
|----------|---------------|---------------|
| **Starting point** | Root directory | Current working directory |
| **Uniqueness** | Globally unique | Depends on working directory |
| **First character** | Separator (/ in UNIX, \\ in Windows) | Not the separator |
| **UNIX example** | /usr/ast/mailbox | mailbox (if cwd is /usr/ast) |
| **Windows example** | \\usr\\ast\\mailbox | mailbox |

- **"." (dot)**: Refers to the current directory
- **".." (dotdot)**: Refers to the parent directory
- Each process has its own working directory; changing it does not affect other processes

#### Directory Operations -- Complete Catalog

| # | Operation | Description |
|---|-----------|-------------|
| 1 | **Create** | Create a directory (empty except for . and ..) |
| 2 | **Delete** | Delete a directory (must be empty -- only . and .. present) |
| 3 | **Opendir** | Open a directory for reading (analogous to opening a file) |
| 4 | **Closedir** | Close a directory to free internal table space |
| 5 | **Readdir** | Return the next entry in an open directory in a standard format |
| 6 | **Rename** | Rename a directory (same as renaming files) |
| 7 | **Link** | Create a hard link: a new directory entry pointing to an existing file's i-node; increments link count |
| 8 | **Unlink** | Remove a directory entry. If file is in only one directory, remove from file system. If in multiple, only the specified path is removed. (UNIX file deletion is actually unlink.) |

### 5.3 File System Implementation (Section 5.3)

#### File System Layout on Disk

```
Entire Disk:
+-----+--------------------+--------------------+-----+
| MBR | Partition 1        | Partition 2        | ... |
+-----+--------------------+--------------------+-----+
       ^
       Partition table at end of MBR

Each Partition:
+------------+-------------+------------------+---------+----------+----------------------+
| Boot block | Super block | Free space mgmt  | I-nodes | Root dir | Files and directories |
+------------+-------------+------------------+---------+----------+----------------------+
```

| Component | Description |
|-----------|-------------|
| **MBR (Master Boot Record)** | Sector 0 of disk; contains boot code + partition table (up to 4 primary partitions). BIOS reads and executes it. Locates the active partition. |
| **Partition table** | At end of MBR; gives starting/ending addresses of each partition; one may be marked active |
| **Boot block** | First block of every partition; contains code to load the OS from that partition. Present even on non-bootable partitions. |
| **Superblock** | Contains all key parameters about the file system (sizes, number of i-nodes, etc.); read into memory at boot or first touch |
| **Free space management** | Information about free blocks (bitmap or linked list) |
| **I-nodes** | Array of data structures, one per file, telling all about the file and where its blocks are |
| **Root directory** | Top of the file system tree |
| **Files and directories** | Remainder of the disk |

**Additional details**:
- Extended partitions allow a linked list of logical partitions beyond the 4-primary limit
- MINIX 3 uses subpartition tables (same structure as primary partition tables)

#### Implementing Files -- Allocation Methods Comparison

| Method | How It Works | Advantages | Disadvantages |
|--------|-------------|------------|---------------|
| **Contiguous allocation** | Each file stored as a contiguous run of disk blocks. Directory stores: first block address + number of blocks. | Simple to implement (just two numbers); excellent read performance (single seek, then full bandwidth); good for CD-ROMs/DVDs | Disk fragmentation over time; must know final file size at creation; compaction prohibitively expensive |
| **Linked list** | Each block contains a pointer to the next block. First word of each block is the pointer; rest is data. | Every disk block usable; no external fragmentation; directory only needs first block address | Random access extremely slow (must traverse from beginning); data per block is no longer a power of two (pointer takes space); extra overhead for full-block reads |
| **Linked list with table in memory (FAT)** | Pointer from each block stored in an in-memory table (File Allocation Table). Directory stores starting block number. | Entire block available for data; random access much easier (chain followed in memory, no disk access); simple directory entry | Entire table must be in memory at all times; for 20-GB disk with 1-KB blocks = 60-80 MB of memory; scales poorly with disk size |
| **I-nodes (index nodes)** | Each file has a data structure listing attributes + disk addresses of its blocks. Only loaded when file is open. | Memory proportional to max open files (not disk size); scales well | Fixed number of disk addresses per i-node; solved by indirect blocks (single, double, triple) adding complexity |

**I-node indirect blocks**:
- Last address in i-node points to a **single indirect block** (containing more disk block addresses)
- Can extend to **double indirect blocks** and **triple indirect blocks**
- This allows files of virtually unlimited size

#### Implementing Directories

| Approach | Description | Used In |
|----------|-------------|---------|
| **Fixed-size entries** | Each entry has fixed-length file name + attributes + disk addresses (or i-node number) | Traditional UNIX (2 bytes i-node + 14 bytes name); MS-DOS (8+3 name + attributes + timestamps + starting block + size) |
| **Variable-length with long name support** | Base entry for 8+3 name; additional entries (in reverse order) hold 13 chars each of long name | Windows 98 (backward compatible with MS-DOS) |
| **I-node-based** | Directory entry is just file name + i-node number; all attributes stored in i-node | UNIX (simple and clean) |
| **MFT-based (NTFS)** | Master File Table with 16 attributes per entry (up to 1 KB each); nonresident attributes for overflow; Unicode filenames; multiple data streams | Windows NTFS |

**UNIX path lookup** (/usr/ast/mbox):
1. Find root directory (first i-node in the i-node array)
2. Look up "usr" in root directory --> get i-node 6
3. I-node 6 points to /usr directory block
4. Look up "ast" in /usr directory --> get i-node 26
5. I-node 26 points to /usr/ast directory block
6. Look up "mbox" --> get i-node 60

#### Disk Space Management

##### Block Size Tradeoffs

| Small Blocks (e.g., 512 B - 1 KB) | Large Blocks (e.g., 8 KB - 64 KB) |
|------------------------------------|-------------------------------------|
| Good disk space utilization | Poor space utilization (internal fragmentation in last block) |
| Poor performance (many seeks, each dominated by seek time + rotational delay) | Good performance (fewer seeks, more data per transfer) |
| Typical: 1 KB in UNIX | Typical: 4 KB is a good compromise |

- Median file size approximately **2 KB** (measured across UNIX and Windows environments)
- Performance and space utilization are **inherently in conflict**
- Access time formula: seek + rotational_delay + (block_size / track_size) x rotation_time
- For modern disks: ~10 ms seek + ~4.17 ms rotational delay dominates; larger blocks amortize this overhead

##### Free Block Tracking

| Method | How It Works | Space Usage | Pros | Cons |
|--------|-------------|-------------|------|------|
| **Linked list of free blocks** | Disk blocks form a linked list; each block holds as many free block numbers as will fit (e.g., 255 for 1-KB block with 32-bit numbers) + 1 pointer to next block | 32 bits per free block | Only one block of pointers in memory at a time; free blocks hold the list | Larger than bitmap except when disk nearly full; harder to allocate contiguous blocks |
| **Bitmap** | One bit per disk block (1 = free, 0 = allocated or vice versa) | 1 bit per block | Compact; easy to find contiguous free blocks if bitmap in memory | Entire bitmap should be in memory for good performance |

- For a 256-GB disk with 1-KB blocks: bitmap needs 32,768 blocks; linked list needs up to ~1 million blocks
- Bitmap is almost always smaller, except on nearly full disks

### 5.4 File System Reliability (Section 5.3.5)

#### Bad Block Management

| Approach | Description |
|----------|-------------|
| **Hardware-level (controller)** | Modern IDE/SCSI controllers provide spare sectors per track/cylinder; automatic sector remapping when retries exceed threshold; transparent to OS |
| **Software-level** | Construct a file containing all bad blocks; removes them from free list; must never read/write the bad block file; care needed during backups |

- When a modern disk runs out of spare sectors, it usually fails catastrophically
- SCSI disks report "recovered error" on remap -- increasing frequency signals impending disk failure

#### Backups

**Two reasons for backups**:
1. Recover from disaster (disk crash, fire, flood)
2. Recover from stupidity (accidental file deletion)

##### Physical vs. Logical Dumps

| Property | Physical Dump | Logical Dump |
|----------|--------------|--------------|
| **Method** | Copies all disk blocks in order from block 0 to last | Starts at specified directories; recursively dumps modified files/directories since a base date |
| **Simplicity** | Extremely simple; likely 100% bug-free | More complex; must handle links, holes, special files |
| **Speed** | Runs at disk speed | Slower due to tree traversal |
| **Skip selected directories** | No | Yes |
| **Incremental dumps** | No | Yes (dump only files changed since last full or incremental dump) |
| **Restore individual files** | No | Yes |
| **Free list handling** | Can skip unused blocks if it has access to free block data | Free list is not dumped; must be reconstructed from scratch after restore |

##### Incremental vs. Full Backups

| Property | Full Backup | Incremental Backup |
|----------|-------------|-------------------|
| **Scope** | Entire file system (or specified subtree) | Only files changed since last full (or last incremental) dump |
| **Time** | Long | Short |
| **Recovery** | Restore single tape | Restore full dump first, then each incremental in order (oldest first) |

**Key backup considerations**:
- Skip executables (reinstall from media), /tmp, /dev (special files)
- Compression saves space but a single bad spot can make entire tape unreadable
- Difficult to back up an active file system (snapshot algorithms exist)
- Physical security of backup tapes is critical; store off-site

#### File System Consistency Checking

##### Block Consistency

The checker (e.g., UNIX `fsck`, Windows `chkdsk`) builds two tables of counters (one for "in-use" counts, one for "in-free-list" counts):

| Scenario | In-Use Count | Free Count | Diagnosis | Fix |
|----------|-------------|------------|-----------|-----|
| **(a) Consistent** | 1 | 0, or 0 and 1 | Normal -- each block appears exactly once in either table | None needed |
| **(b) Missing block** | 0 | 0 | Block not in any file and not in free list; wastes space | Add block to free list |
| **(c) Duplicate in free list** | 0 | 2 | Block appears twice in free list (impossible with bitmap) | Rebuild the free list |
| **(d) Duplicate data block** | 2 | 0 | Same block claimed by two files -- worst case | Allocate a free block, copy contents, give copy to one file; report error |

##### File (Directory) Consistency

- Build a table of per-file usage counts by traversing all directories recursively
- Compare usage counts with link counts stored in i-nodes
- **Link count too high**: File wastes space (i-node not freed even when all directory entries removed). Fix: set link count to actual value.
- **Link count too low**: Potentially catastrophic -- removing one directory entry causes premature i-node/block release. Fix: set link count to actual value.

Additional checks: i-node numbers within range, valid modes, suspicious permissions (e.g., 0007), directories with >1000 entries, SETUID files in user directories.

### 5.5 File System Performance (Sections 5.3.6 - 5.3.7)

#### Block Cache / Buffer Cache

- A collection of blocks logically belonging on disk but kept in memory for performance
- **Lookup**: Hash device+block address; follow collision chain (linked list)
- **Eviction**: Bidirectional LRU list through all cached blocks
- **Modified LRU**: Two considerations override pure LRU:
  1. **Is the block likely to be needed again soon?** Blocks unlikely to be re-referenced go to front of LRU (reused quickly); blocks likely needed again go to rear (kept longer)
  2. **Is the block essential to file system consistency?** Critical blocks (i-node, directory, indirect blocks) that have been modified are written to disk **immediately**, regardless of LRU position

| Strategy | Description | Used By |
|----------|-------------|---------|
| **Write-back** | Modified blocks stay in cache; sync flushes all every ~30 seconds | UNIX (update daemon calls sync in a loop) |
| **Write-through** | Every modified block written to disk immediately | Windows (originally for floppies; now used for removable media) |

- UNIX: at most 30 seconds of work lost on crash
- Removing media without sync on UNIX causes data loss/corruption

#### Block Read-Ahead

- When file system produces block k, it checks if block k+1 is in cache; if not, schedules a read for it
- Only works for **sequentially accessed** files; harmful for random access (wastes bandwidth, evicts useful blocks)
- Each open file has a bit tracking "sequential access mode" vs. "random access mode"
- A seek clears the bit; sequential reads set it again

#### Reducing Disk Arm Motion

| Technique | Description |
|-----------|-------------|
| **Block clustering** | Allocate disk storage in groups of consecutive blocks (e.g., 2-block units); reduces seeks by factor of 2 for sequential reads |
| **Rotational positioning** | Place consecutive file blocks in same cylinder |
| **I-node placement (middle)** | Put i-nodes in middle of disk instead of start; reduces average seek to first block by half |
| **Cylinder groups** | Divide disk into cylinder groups, each with own i-nodes, blocks, and free list. When creating a file, find a block in same cylinder group as i-node. (McKusick et al., 1984) |

#### Log-Structured File Systems (LFS)

**Motivation**: CPUs getting faster, RAM growing, disk caches increasing --> most reads satisfied from cache --> most disk accesses are writes --> small writes are very inefficient (50 us write preceded by 10 ms seek + 4 ms rotation = fraction of 1% efficiency).

**How LFS works**:

| Aspect | Detail |
|--------|--------|
| **Core idea** | Structure the entire disk as a log. All pending writes buffered in memory, then written as a single contiguous **segment** (~1 MB) at the end of the log. |
| **Segment contents** | I-nodes, directory blocks, data blocks, all mixed together. Each segment starts with a **segment summary**. |
| **I-nodes** | Same structure as UNIX but scattered throughout the log. Located via an **i-node map** (indexed by i-node number, cached in memory). |
| **Reading** | Use i-node map to find i-node; from i-node, find blocks as usual. |
| **Disk full problem** | A **cleaner thread** scans the log circularly: reads segment summaries, checks if i-nodes/blocks still current, discards dead data, compacts live data into new segments, frees old segments. Disk is a big circular buffer. |
| **Performance** | Outperforms UNIX by an order of magnitude on small writes; equal or better for reads and large writes. |

**Tradeoffs**:

| Pro | Con |
|-----|-----|
| Nearly full disk bandwidth for writes | Complex bookkeeping (cleaner must update i-node map when relocating blocks) |
| Excellent small-write performance | Cleaner thread overhead |
| Segment-level crash recovery | Reads may require i-node map lookup first |

### 5.6 Security (Section 5.4)

#### Security Threats Taxonomy

| Goal | Threat | Description |
|------|--------|-------------|
| **Data confidentiality** | Exposure of data | Unauthorized reading of secret data |
| **Data integrity** | Tampering with data | Unauthorized modification, removal, or addition of false data. Usually more important than confidentiality. |
| **System availability** | Denial of service | Making the system unusable (e.g., flooding a server with requests) |

**Privacy** (protecting individuals from misuse of personal information) is also a concern but involves legal/moral issues beyond the technical scope.

#### Intruder Categories

| Category | Description |
|----------|-------------|
| **Casual prying by nontechnical users** | Read other people's email/files when no barriers exist |
| **Snooping by insiders** | Students, sysadmins, operators treating security breach as a personal challenge |
| **Determined attempts to make money** | Bank programmers stealing funds (truncating interest, siphoning dormant accounts, blackmail) |
| **Commercial or military espionage** | Well-funded attempts to steal programs, trade secrets, technology (wiretapping, electromagnetic radiation) |

#### Generic Security Attacks

| # | Attack | Description |
|---|--------|-------------|
| 1 | **Scavenge memory/disk** | Request memory pages, disk space, or tapes and read previous owner's data (systems that don't erase before allocation) |
| 2 | **Illegal/unreasonable system calls** | Try illegal system calls, legal calls with illegal parameters, or legal calls with unreasonable parameters |
| 3 | **Interrupt login sequence** | Hit DEL/RUBOUT/BREAK during login; password checker may be killed and login considered successful |
| 4 | **Modify OS structures in user space** | Change fields in complex data structures passed to the system (especially mainframe open-file structures) |
| 5 | **Spoof login** | Write a program that displays "login:" prompt, captures username/password |
| 6 | **Try forbidden operations** | Look for "Do not do X" in manuals; try variations of X |
| 7 | **Trapdoor** | Convince a system programmer to skip security checks for your login name |
| 8 | **Bribery** | Bribe the computer center director's secretary (has easy access, usually poorly paid) |

#### Accidental Data Loss Causes

1. **Acts of God**: fires, floods, earthquakes, wars, riots, rats gnawing tapes
2. **Hardware/software errors**: CPU malfunctions, unreadable disks, telecom errors, program bugs
3. **Human errors**: incorrect data entry, wrong tape mounted, wrong program run, lost media

#### Saltzer & Schroeder's Design Principles for Security

| # | Principle | Description |
|---|-----------|-------------|
| 1 | **System design should be public** | Do not assume the intruder won't know how the system works. Security through obscurity is delusion. |
| 2 | **Default should be no access** | Errors denying legitimate access are reported faster than errors permitting unauthorized access. |
| 3 | **Check for current authority** | Do not cache permission decisions. Check on every access, not just at open time. (A user who opens a file and keeps it open for weeks retains access even if protection changed.) |
| 4 | **Principle of least privilege** | Give each process the minimum privileges needed. Fine-grained protection limits damage from Trojan horses. |
| 5 | **Simple, uniform mechanism in lowest layers** | Protection mechanism should be simple, uniform, and built into the lowest layers. Retrofitting security to an insecure system is nearly impossible. |
| 6 | **Psychologically acceptable** | If protecting files is too much work, users won't do it. The scheme must be easy enough that users actually use it. |

#### User Authentication Methods

| Method | Category | How It Works | Strengths | Weaknesses |
|--------|----------|-------------|-----------|------------|
| **Passwords** | Something you know | User types password; system encrypts and compares with stored encrypted password | Easy to understand and implement | 86% of passwords found in dictionary attacks (Morris & Thompson); users pick weak passwords |
| **Salted passwords** | Something you know (enhanced) | Associate an n-bit random number (salt) with each password; concatenate and encrypt together; salt stored in cleartext | Attacker must precompute 2^n versions of each candidate password; UNIX uses n=12 | Does not protect user whose password is their own name |
| **One-time passwords** | Something you know | Book of passwords; each login uses the next one | Even if discovered, password is useless for next login | User must not lose the password book |
| **Challenge-response** | Something you know | User picks an algorithm (e.g., x^2); system sends argument (7), user responds (49) | Can vary by time, terminal, day | Requires user to perform computation |
| **Personal questions** | Something you know | Long list of questions/answers stored encrypted; random question at login | User doesn't need to write anything down | Limited question space |
| **Physical tokens** | Something you have | Plastic card with magnetic stripe; combined with password (ATM model) | Two-factor authentication | Card can be stolen |
| **Fingerprint reader** | Something you are | Terminal reads fingerprint; compared to database | Hard to forge | Privacy concerns; user acceptance |
| **Voiceprint** | Something you are | Terminal analyzes voice pattern | Hard to forge | Environmental noise; user acceptance |
| **Signature analysis** | Something you are | Special pen; analyzes pen motions (not just final signature) | Forger can copy signature but not pen motion order | Requires special hardware |
| **Finger length** | Something you are | Device measures length of each finger; compared to database | Surprisingly practical; non-intrusive | Requires special hardware |

**Countermeasures**:
- Restrict login to specific terminals, days, hours
- Dial-back systems (break connection after login, call back at agreed number)
- Minimum 10 seconds to check password on dial-up; increasing delay after failures; disconnect after 3 failures
- Log all logins; report previous login time/terminal
- Honeypot logins (e.g., guest/guest) to catch intruders

### 5.7 Protection Mechanisms (Section 5.5)

#### Protection Domains

- A **domain** is a set of (object, rights) pairs, where each pair specifies an object and which operations are permitted
- Often corresponds to a single user, but can be more general
- A **protection matrix** has rows = domains, columns = objects; each cell lists permitted rights
- Domains themselves can be objects with an **Enter** right (enabling domain switching)

**UNIX implementation**:
- Domain = (UID, GID) combination
- Two halves per process: user part and kernel part (system call = domain switch)
- SETUID/SETGID programs cause domain switch (new effective UID/GID = different set of accessible files)

#### Access Control Lists (ACLs)

**What they are**: The protection matrix stored **by column** -- each object has an ordered list of (domain, rights) entries.

**How they work**:
- Each file has an ACL; entries scanned in order; first match taken
- Entries specify UID (or UID,GID pair) and rights (R, W, X)
- **Groups**: Entries can use (UID, GID) pairs or standalone UIDs/GIDs
- **Wildcards**: `tana, *: RW` grants access regardless of group
- **Selective blocking**: `virgil, *: (none); *, *: RW` blocks Virgil specifically

**UNIX permission bits** (simplified ACL with exactly 3 domains):
- Owner / Group / Others, each with Read / Write / Execute
- 9-bit representation (e.g., rwxr-xr-x = 755)
- Special bits: SETUID, SETGID

**Revocation**: Straightforward -- edit the ACL. But only effective on future opens; already-open files retain prior permissions.

#### Capabilities

**What they are**: The protection matrix stored **by row** -- each process has a **capability list (C-list)** of (object-identifier, rights-bitmap) entries.

**Three methods to protect capabilities from tampering**:

| Method | Description | Example System |
|--------|-------------|----------------|
| **Tagged architecture** | Each memory word has an extra tag bit (modifiable only in kernel mode) indicating whether it contains a capability | IBM AS/400 |
| **Kernel-managed C-list** | Capabilities kept inside the OS; referenced by position (like file descriptors) | Hydra |
| **Cryptographic protection** | Capabilities kept in user space; include f(Object, Rights, Check) where Check is a server-side secret | Amoeba |

**Generic capability rights**:
1. Copy capability (create new capability for same object)
2. Copy object (create duplicate object with new capability)
3. Remove capability (delete entry from C-list; object unaffected)
4. Destroy object (permanently remove object and capability)

#### ACLs vs. Capabilities Comparison

| Property | ACLs | Capabilities |
|----------|------|--------------|
| **Matrix storage** | By column (per object) | By row (per process) |
| **Access check** | Potentially long search of ACL entries | No search needed ("use capability 3") -- very efficient |
| **Granting universal access** | Must enumerate all users (unless groups supported) | N/A (give capability to each user) |
| **Process encapsulation (sandboxing)** | Difficult | Elegant -- give process only the capabilities it needs (principle of least privilege) |
| **Selective revocation** | Easy -- edit the ACL | Difficult -- hard to find all outstanding capabilities; no selective revocation (revoking one user without affecting others) |
| **Object deletion** | No orphan problem | Capabilities can become orphaned if object deleted |

#### Covert Channels

**What they are**: Information channels not intended for communication, used by a confined server to leak information to a collaborator, even when all explicit communication paths are blocked.

**The confinement problem** (Lampson, 1973): Design a system where an encapsulated server process cannot leak client data to a collaborator process. Three processes: client (provides confidential data), server (processes data), collaborator (conspires with server to steal data).

**Examples of covert channels**:

| Channel | Mechanism |
|---------|-----------|
| **CPU modulation** | Server computes hard (sends 1) or sleeps (sends 0) for fixed intervals; collaborator detects via response time |
| **Paging rate** | Many page faults = 1; no page faults = 0 |
| **File locking** | Lock a prearranged file = 1; unlock = 0. Can use acknowledgment protocol with additional files for reliability. Can be widened to byte-wide (8 signaling files). |
| **Resource acquisition** | Acquire a dedicated resource (tape drive, plotter) = 1; release it = 0 |
| **File existence** | Create a file = 1; remove it = 0 (collaborator uses access() to check) |
| **Billing channel** | Encode secret data in the reported computation bill (e.g., $100.53 encodes $53,000 income) |

- Covert channels are noisy but can use **error-correcting codes** (Hamming codes) for reliability
- No protection model based on objects and domains can prevent covert channels
- **In practice, little can be done** -- degrading system performance to reduce covert channel bandwidth is unattractive

### 5.8 MINIX 3 Key Design Decisions (Sections 5.6 - 5.7)

| Design Decision | Detail |
|-----------------|--------|
| **File system runs in user space** | A big C program; user processes send messages to it. Essentially a network file server on the same machine. Can be modified/tested independently; easily portable. |
| **Message-based interface** | All file operations done via message passing (request/reply pattern) |
| **I-node based** | Uses UNIX-style i-nodes (64 bytes each); i-node 1 = root directory |
| **Bitmaps for free space** | Separate bitmaps for i-nodes and zones (data allocation units) |
| **Zones** | Disk storage allocated in units of 2^n blocks (zones); zone size >= block size; reduces number of disk addresses per i-node |
| **Block cache** | LRU-based buffer cache; hash table for lookup; doubly-linked list for LRU ordering |
| **Block size** | Boot block and superblock always 1024 bytes; rest uses configurable block size (default larger) |
| **Superblock** | Contains: number of i-nodes, number of zones, bitmap sizes, block size, zone size, max file size, magic number |
| **Path lookup** | Component-by-component directory traversal using i-nodes (same algorithm as generic UNIX) |
| **File descriptors** | Per-process file descriptor table maps to system-wide open file table (filp table) which maps to in-memory i-node table |
| **File locking** | POSIX-style advisory locking supported |
| **Pipes** | Implemented as files in the file system; use same read/write mechanisms |
