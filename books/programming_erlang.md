# Programming Erlang, Second Edition — Companion Reference

**Source**: *Programming Erlang: Software for a Concurrent World, Second Edition* by Joe Armstrong (Pragmatic Bookshelf, 2013)

---

## Table of Contents

1. [Language Fundamentals](#1-language-fundamentals)
2. [Data Types and Pattern Matching](#2-data-types-and-pattern-matching)
3. [Functions and Modules](#3-functions-and-modules)
4. [Sequential Programming Patterns](#4-sequential-programming-patterns)
5. [Concurrent Programming](#5-concurrent-programming)
6. [Error Handling and Fault Tolerance](#6-error-handling-and-fault-tolerance)
7. [Distributed Erlang](#7-distributed-erlang)
8. [File I/O](#8-file-io)
9. [Networking: TCP and UDP](#9-networking-tcp-and-udp)
10. [Binary Data and Bit Syntax](#10-binary-data-and-bit-syntax)
11. [ETS, DETS, and Mnesia](#11-ets-dets-and-mnesia)
12. [OTP Behaviors](#12-otp-behaviors)
13. [OTP Supervision and Applications](#13-otp-supervision-and-applications)
14. [Performance and Multicore](#14-performance-and-multicore)
15. [Programming Idioms](#15-programming-idioms)
16. [Third-Party Tooling: Rebar and Cowboy](#16-third-party-tooling-rebar-and-cowboy)
17. [OTP Templates](#17-otp-templates)
18. [Socket Application: lib_chan](#18-socket-application-lib_chan)
19. [Quick-Reference Tables](#19-quick-reference-tables)

---

## 1. Language Fundamentals

### Execution Model

- Every Erlang program is a set of **modules**. Each module is a file `Mod.erl`, compiled to `Mod.beam`.
- Programs execute as **processes** (not OS threads). Processes are lightweight (~300 words heap), created in microseconds, and numbered in the millions on one machine.
- No shared memory between processes. All inter-process communication is by **message passing**.

### Compilation and Running

```bash
# Compile a module
erlc module.erl

# Start Erlang shell
erl

# Compile in shell
c(module).

# Call a function
module:function(args).

# Run without shell (script style)
erl -noshell -s module function -s init stop
```

### Module Structure

```erlang
-module(mymod).               % must match filename
-export([f/1, g/2]).          % explicitly exported functions
-import(lists, [map/2]).      % optional: import to call without qualifier
-define(CONST, 42).           % macro constant
-record(name, {field1, field2 = default}). % record definition

% Function clauses — first match wins
f(0) -> zero;
f(N) when N > 0 -> positive;
f(_) -> negative.
```

### Variable Rules

- Variables start with uppercase or `_`. Single-assignment: once bound, cannot change.
- `_` is a wildcard that matches anything and creates no binding.
- Unbound variables cause a `badmatch` error if used.

### Atoms

- Start with lowercase or are enclosed in single quotes: `ok`, `error`, `'Node@host'`.
- Atoms are global constants. Comparison is by value, extremely fast (pointer equality in VM).

---

## 2. Data Types and Pattern Matching

### Primitive Types

| Type | Examples | Notes |
|------|----------|-------|
| Integer | `42`, `-7`, `16#FF`, `$A` | Arbitrary precision (bignum) |
| Float | `3.14`, `1.0e10` | IEEE 754 double |
| Atom | `ok`, `error`, `'my atom'` | Global constant |
| Pid | `<0.31.0>` | Process identifier |
| Reference | `#Ref<0.1.2.3>` | Unique token from `make_ref()` |
| Fun | `fun(X) -> X+1 end` | First-class function value |
| Port | `#Port<0.3>` | External process handle |

### Compound Types

**Tuple**: fixed-size ordered container
```erlang
{a, 1, "hello"}
{point, 3, 4}
element(1, T)    % 1-indexed extraction
setelement(2, T, NewVal)
tuple_size(T)
```

**List**: linked list, head/tail structure
```erlang
[1, 2, 3]
[H|T] = [1, 2, 3]  % H=1, T=[2,3]
[a, b | Rest]       % proper list requires Rest=[] at end
length(L)
```

**Binary**: sequence of bits/bytes
```erlang
<<"hello">>        % 8-bit bytes
<<1, 2, 3>>        % byte values
<<X:16, Y:8>>      % bit pattern
bit_size(B)
byte_size(B)
```

**String**: list of integer character codes (not a native type)
```erlang
"hello"  % = [104, 101, 108, 108, 111]
```

**Map** (R17+): key-value store
```erlang
#{key => val, k2 => v2}
maps:get(Key, Map)
maps:put(Key, Val, Map)
```

### Record Syntax (Compile-time Macro)

```erlang
-record(person, {name, age = 0}).

P = #person{name = "Joe"},
P#person.name,           % field access
P#person{age = 30},     % update (creates new record)

% Pattern matching
#person{name = N} = P.  % binds N to name field
```

### Pattern Matching

Pattern matching is the primary control structure. Used in:
- `=` operator: `{X, Y} = {1, 2}`
- Function clause heads: `f({ok, Val}) -> ...`
- `case` expressions
- `receive` clauses

Rules:
- Bound variables match by value: `X = 1, X = 1` succeeds; `X = 1, X = 2` fails.
- `_` matches anything, creates no binding.
- Patterns can be nested arbitrarily.

### Guards

Guards are boolean tests allowed in function heads and `case`/`receive`:

```erlang
f(X) when is_integer(X), X > 0 -> positive;
f(X) when is_float(X) -> float;
f(_) -> other.
```

Guard BIFs: `is_integer/1`, `is_float/1`, `is_atom/1`, `is_list/1`, `is_tuple/1`, `is_binary/1`, `is_pid/1`, `is_function/1`, `is_function/2`, `is_record/2`, `is_number/1`, `is_boolean/1`, `is_reference/1`, `is_port/1`.

Guard tests: `X > Y`, `X =:= Y` (exact equals), `X =/= Y`, `X == Y` (coerce), `X /= Y`, `X >= Y`, `X =< Y`.

Guards cannot contain arbitrary function calls (side-effect free requirement). Multiple guards in same clause separated by `,` are AND; clauses separated by `;` are OR.

### Operators

```erlang
% Arithmetic
+  -  *  /      % /  always produces float for integers unless both args integer
div  rem        % integer division and remainder
abs(X)

% List
[H|T]           % construct
++  --          % append, subtract

% Comparison
=:=   =/=       % exact (type + value)
==    /=        % loose (coerce numbers)
<  >  =<  >=

% Boolean
and  or  not    % evaluate both sides
andalso  orelse % short-circuit

% Bitwise
band  bor  bxor  bnot  bsl  bsr
```

---

## 3. Functions and Modules

### Function Definitions

```erlang
% Named function with multiple clauses (pattern-dispatched)
factorial(0) -> 1;
factorial(N) when N > 0 -> N * factorial(N-1).

% Anonymous function (fun)
F = fun(X) -> X * 2 end,
F(5).   % = 10

% Fun referring to named function
lists:map(fun math:sqrt/1, [4.0, 9.0]).
```

### Higher-Order Functions

```erlang
lists:map(fun(X) -> X*2 end, [1,2,3]).     % [2,4,6]
lists:filter(fun(X) -> X > 2 end, [1,2,3]). % [3]
lists:foldl(fun(X, Acc) -> X+Acc end, 0, [1,2,3]). % 6
lists:foreach(fun(X) -> io:format("~p~n",[X]) end, L).
```

### List Comprehensions

```erlang
[X*2 || X <- [1,2,3], X > 1].  % [4,6]
[{X,Y} || X <- [1,2], Y <- [a,b]].  % [{1,a},{1,b},{2,a},{2,b}]
```

### Module Attributes

```erlang
-module(name).        % required, must match filename
-export([f/arity]).   % public API
-import(Mod, [f/a]).  % import to call without module prefix
-compile(export_all). % export everything (development only)
-behaviour(gen_server). % OTP behavior declaration
-vsn("1.0").          % version string for hot code upgrade
-define(NAME, val).   % macro
-include("file.hrl"). % include header file
```

### Special Variables in Modules

- `?MODULE` — current module name as atom
- `?LINE` — current line number
- `?FILE` — current filename

### Code Loading

```erlang
code:load_file(Module)       % load .beam file
code:add_path("./ebin")      % add to load path
code:all_loaded()            % list loaded modules
erlang:load_module(Mod, Bin) % low-level: load from binary
```

### Hot Code Upgrade

```erlang
% Two versions of a module can be loaded simultaneously.
% Fully-qualified calls (Mod:Func) use the latest version.
% Internal calls use whichever version the process is running.

% In a loop, always use fully-qualified recursive call:
loop(State) ->
    receive
        Msg -> ?MODULE:loop(handle(Msg, State))  % picks up new code
    end.

% spawn with MFA supports upgrade; spawn with Fun does NOT.
spawn(Mod, Func, Args)    % good for hot upgrade
spawn(fun() -> ... end)   % cannot be upgraded
```

---

## 4. Sequential Programming Patterns

### Case Expression

```erlang
case Expression of
    Pattern1 [when Guard1] -> Body1;
    Pattern2 [when Guard2] -> Body2;
    _                      -> DefaultBody
end.
```

### If Expression

```erlang
if
    X > 0  -> positive;
    X < 0  -> negative;
    true   -> zero      % 'true' is the else clause
end.
```

### Try/Catch

```erlang
try Expr of
    Val -> ...
catch
    throw:Reason  -> ...;
    error:Reason  -> ...;
    exit:Reason   -> ...
after
    AlwaysRun
end.
```

### Exception Raising

```erlang
throw(Term)       % throw an exception (can be caught)
error(Reason)     % raises error:Reason with stack trace
exit(Reason)      % raises exit:Reason
```

### Catch Expression (Legacy)

```erlang
catch Expr
% Returns the value if no exception.
% Returns {'EXIT', Reason} on exit/error.
% Returns thrown value on throw.
```

### Apply

```erlang
apply(Mod, Func, ArgList)
% Equivalent to Mod:Func(A1, A2, ...) but dynamic.
```

### String and I/O Formatting

```erlang
io:format("~p~n", [Term])    % pretty-print term + newline
io:format("~w~n", [Term])    % write (compact)
io:format("~s~n", [Str])     % string
io:format("~f~n", [Float])   % float: 6 decimal places
io:format("~e~n", [Float])   % scientific notation
io:format("~.2f~n", [3.14])  % 2 decimal places
io:format(Fd, "~p~n", [T])   % write to file descriptor

io_lib:format("~p", [T])     % returns formatted string (iolist)
lists:flatten(io_lib:format("~p", [T]))  % flatten to flat string
```

### Type Conversions

```erlang
integer_to_list(42)          % "42"
list_to_integer("42")        % 42
float_to_list(3.14)
list_to_float("3.14")
atom_to_list(hello)          % "hello"
list_to_atom("hello")        % hello
atom_to_binary(hello, utf8)
binary_to_atom(<<"hello">>, utf8)
integer_to_binary(42)
binary_to_integer(<<"42">>)
list_to_binary("hello")      % <<"hello">>
binary_to_list(<<"hello">>)  % "hello"
term_to_binary(Term)         % serialize any term
binary_to_term(Bin)          % deserialize
```

---

## 5. Concurrent Programming

### Core Primitives

```erlang
Pid = spawn(fun() -> loop() end)
Pid = spawn(Module, Function, ArgList)   % preferred for hot upgrade

Pid ! Message                            % send (asynchronous, always succeeds)

receive
    Pattern1 [when Guard1] -> Expr1;
    Pattern2               -> Expr2
after Timeout ->
    ExprTimeout
end
```

### Spawn Variants

```erlang
spawn(Fun)              % spawn unlinked
spawn(M, F, A)
spawn_link(Fun)         % spawn and link atomically (preferred)
spawn_link(M, F, A)
spawn_monitor(Fun)      % spawn and monitor atomically
```

### Receive Details

- Messages accumulate in the process mailbox (a FIFO queue).
- `receive` does **selective receive**: scans the mailbox for the first message matching any pattern; non-matching messages go into a **save queue** and are re-checked on the next receive.
- Overloaded mailboxes cause performance degradation because each receive scans the save queue.
- If no pattern matches and no `after`, the process suspends indefinitely.

### Receive Timeout

```erlang
receive
    {reply, Val} -> Val
after 5000 ->
    timeout
end.

% after 0 — check mailbox, return immediately if empty (priority receive trick)
% after infinity — wait forever (same as omitting after clause)
```

### Priority Receive Pattern

```erlang
% Process high-priority messages before others
priority_receive() ->
    receive
        {alarm, X} -> {alarm, X}
    after 0 ->
        receive Any -> Any end
    end.
```

### Client-Server Template

```erlang
-module(myserver).
-export([start/0, rpc/2]).

start() -> spawn(?MODULE, loop, [initial_state]).

rpc(Pid, Request) ->
    Pid ! {self(), Request},
    receive
        {Pid, Response} -> Response
    end.

loop(State) ->
    receive
        {From, Request} ->
            {Reply, NewState} = handle(Request, State),
            From ! {self(), Reply},
            loop(NewState)
    end.
```

Critical: include `self()` in request and match `{Pid, Response}` in receive — prevents interleaving of concurrent RPC replies.

### Registered Processes

```erlang
register(Name, Pid)    % register Pid under atom Name
unregister(Name)       % remove registration
whereis(Name)          % -> Pid | undefined
registered()           % -> [Name]

% Sending to registered process
Name ! Message         % equivalent to whereis(Name) ! Message
```

Registered processes are automatically unregistered on death.

### Tail Recursion in Loops

A server loop MUST call itself as the last expression to avoid stack growth:

```erlang
% CORRECT — tail recursive
loop(State) ->
    receive Msg -> loop(handle(Msg, State)) end.

% WRONG — not tail recursive
loop(State) ->
    receive Msg ->
        R = loop(handle(Msg, State)),
        R
    end.
```

### on_exit Pattern (Process Lifecycle)

```erlang
on_exit(Pid, Fun) ->
    spawn(fun() ->
        Ref = monitor(process, Pid),
        receive
            {'DOWN', Ref, process, Pid, Why} -> Fun(Why)
        end
    end).
```

### keep_alive Pattern

```erlang
keep_alive(Name, Fun) ->
    register(Name, Pid = spawn(Fun)),
    on_exit(Pid, fun(_Why) -> keep_alive(Name, Fun) end).
```

### Process Dictionary (Use Sparingly)

```erlang
put(Key, Value)    % store in process-local dictionary
get(Key)           % retrieve
get()              % all {Key, Value} pairs
erase(Key)         % remove
erase()            % clear all
```

Use only for optimization; makes code harder to reason about.

---

## 6. Error Handling and Fault Tolerance

### Philosophy

- **Let it crash**: do not write defensive code that handles every error. Write code for the expected case only.
- **Let some other process fix it**: use a separate process (supervisor) to detect crashes and take corrective action.
- Error signals propagate; supervisors restart failed workers.

### Process Types

| Type | Behavior on EXIT signal |
|------|------------------------|
| Normal process | Dies (propagates signal) |
| System process (`trap_exit = true`) | Converts signal to `{'EXIT', Pid, Why}` message |

```erlang
process_flag(trap_exit, true)   % become a system process
```

### Links

- **Bidirectional**: if either process dies, both receive exit signal.
- Creating a link: `link(Pid)` (unsafe if Pid might already be dead)
- Atomic spawn+link: `spawn_link(Fun)` or `spawn_link(M, F, A)` — always preferred.

Exit signal handling:
- Normal processes receiving `{'EXIT', Pid, Reason}` where `Reason /= normal` die themselves.
- System processes receive `{'EXIT', Pid, Reason}` as a message.
- `{'EXIT', Pid, normal}` is silently discarded by normal processes.

### Monitors (Unidirectional)

```erlang
Ref = erlang:monitor(process, Pid)
% Sends {'DOWN', Ref, process, Pid, Why} to monitoring process when Pid dies.
% Non-linking: monitoring process is unaffected.
% Can monitor by registered name: erlang:monitor(process, {Name, Node})

erlang:demonitor(Ref)           % cancel monitor
erlang:demonitor(Ref, [flush])  % cancel and remove any pending DOWN message
```

### Exit Signals

```erlang
exit(Reason)          % terminate self with Reason (sends exit signal to linked processes)
exit(Pid, Reason)     % send fake exit signal to Pid (caller continues)
exit(Pid, kill)       % untrappable kill signal — bypasses trap_exit
```

### Error Classification

| Exception type | Raised by | Caught by |
|---------------|-----------|-----------|
| `error` | `error(R)`, bad match, function clause, etc. | `catch error:R` |
| `exit` | `exit(R)` | `catch exit:R` |
| `throw` | `throw(R)` | `catch throw:R` |

### Race Condition Warning

`spawn` then `link` has a gap — process might die before link is established. Always use `spawn_link` to atomically create and link.

---

## 7. Distributed Erlang

### Node Naming

```bash
# Short names (LAN only)
erl -sname mynode

# Long names (Internet-routable)
erl -name mynode@hostname.domain.com
```

### Cookie Authentication

Nodes authenticate using a shared cookie. Nodes with identical cookies can communicate.

```bash
# Set cookie at startup
erl -sname node1 -setcookie mysecret
```

```erlang
% Set/get cookie programmatically
erlang:set_cookie(Node, Cookie)
erlang:get_cookie()
```

Cookie is stored in `$HOME/.erlang.cookie` (file mode 600). Never transmitted in the clear; used as a shared secret for challenge/response.

### Distribution BIFs

```erlang
node()              % current node name
nodes()             % list of connected nodes
node(Pid)           % node of a Pid
is_alive()          % true if node is distributed

% Connect to a remote node
net_adm:ping(Node)  % -> pong | pang

% Spawn on remote node
spawn(Node, Fun)
spawn(Node, Mod, Func, Args)
spawn_link(Node, Fun)
spawn_link(Node, Mod, Func, Args)

% Monitor a node
monitor_node(Node, true)   % start monitoring
monitor_node(Node, false)  % stop monitoring
% Delivers {nodedown, Node} message if node goes down
```

### RPC

```erlang
rpc:call(Node, Mod, Func, Args)           % synchronous, returns result or {badrpc, Why}
rpc:cast(Node, Mod, Func, Args)           % asynchronous, fire and forget
rpc:multicall(Nodes, Mod, Func, Args)     % call on all nodes
```

### Connecting Nodes

```bash
# On node1
erl -sname node1 -setcookie secret

# On node2
erl -sname node2 -setcookie secret
```

```erlang
% In shell on node2
net_adm:ping('node1@hostname').  % -> pong
nodes().  % ['node1@hostname']
```

### Remote Sending

```erlang
{RegisteredName, Node} ! Message   % send to registered process on remote node
Pid ! Message                       % Pid already encodes its node
```

---

## 8. File I/O

### Reading Files

```erlang
% Read all terms (Erlang syntax, dot-terminated)
{ok, Terms} = file:consult("data.dat").

% Read one term at a time (interactive)
{ok, Fd} = file:open("data.dat", [read]),
{ok, Term} = io:read(Fd, ''),
file:close(Fd).

% Read one line at a time
{ok, Fd} = file:open("data.dat", [read]),
Line = io:get_line(Fd, ''),

% Read entire file as binary (most efficient)
{ok, Bin} = file:read_file("data.bin").

% Random access (read N bytes at offset Pos)
{ok, Fd} = file:open("data.bin", [read, binary]),
{ok, Data} = file:pread(Fd, Pos, N).
```

### Writing Files

```erlang
% Write binary/string to file (single syscall — most efficient)
file:write_file("out.dat", IoList).

% Write via io:format
{ok, Fd} = file:open("out.dat", [write]),
io:format(Fd, "~p.~n", [Term]),
file:close(Fd).

% Append mode
{ok, Fd} = file:open("log.txt", [write, append]).
```

### File Modes

| Mode | Description |
|------|-------------|
| `read` | Read-only |
| `write` | Write (truncates existing) |
| `append` | Write, preserve existing |
| `binary` | Return data as binaries |
| `raw` | Bypass Erlang I/O system (faster) |
| `{delayed_write, Size, Delay}` | Buffered write |
| `read_ahead` | Buffered read |

### File Info

```erlang
{ok, Info} = file:read_file_info("path").
% Info is #file_info{} record with fields:
% size, type, access, atime, mtime, ctime, mode, links, major_device, minor_device, inode, uid, gid
```

### Directory Operations

```erlang
file:list_dir(".")          % list directory
file:make_dir("newdir")     % create directory
file:del_dir("emptydir")    % remove empty directory
file:delete("file.txt")     % delete file
file:rename(Old, New)       % rename/move
file:get_cwd()              % current working directory
file:set_cwd("newdir")      % change directory
```

### I/O Lists

I/O lists are deep lists of binaries and integers 0–255. The Erlang I/O system flattens them automatically. Use them to build output efficiently without copying:

```erlang
% Efficient string building
IoList = ["Hello", <<", ">>, "World", $!],
file:write_file("out.txt", IoList).
% Never need to flatten — file:write_file accepts iolist()
```

---

## 9. Networking: TCP and UDP

### TCP Server (Parallel)

```erlang
start_server(Port) ->
    {ok, Listen} = gen_tcp:listen(Port, [binary, {packet, 4},
                                         {reuseaddr, true},
                                         {active, false}]),
    spawn(fun() -> accept_loop(Listen) end).

accept_loop(Listen) ->
    {ok, Socket} = gen_tcp:accept(Listen),
    spawn(fun() -> accept_loop(Listen) end),  % immediately spawn next acceptor
    handle_connection(Socket).
```

### TCP Client

```erlang
{ok, Socket} = gen_tcp:connect("hostname", Port,
                                [binary, {packet, 4}, {active, false}]),
gen_tcp:send(Socket, Data),
{ok, Reply} = gen_tcp:recv(Socket, 0),  % 0 = any length
gen_tcp:close(Socket).
```

### Packet Framing Options

| Option | Description |
|--------|-------------|
| `{packet, 0}` | Raw bytes — application must frame |
| `{packet, 1}` | 1-byte length prefix |
| `{packet, 2}` | 2-byte length prefix |
| `{packet, 4}` | 4-byte length prefix (most common) |
| `{packet, http}` | HTTP packet parsing |
| `{packet, line}` | Line-delimited |

### Active Socket Modes

```erlang
% Active true: messages delivered as {tcp, Sock, Data}
% Risk: sender can flood receiver's mailbox
{active, true}

% Active false: blocking — must call gen_tcp:recv/2
% Risk: sender blocked if receiver slow; but rate is controlled
{active, false}

% Active once: delivers ONE message then switches to passive
% Best for traffic shaping
{active, once}
% After receiving {tcp, Sock, Data}, re-enable:
inet:setopts(Sock, [{active, once}])
```

### Active-Once Flow Control Pattern

```erlang
loop(Socket) ->
    inet:setopts(Socket, [{active, once}]),
    receive
        {tcp, Socket, Data} ->
            handle(Data),
            loop(Socket);
        {tcp_closed, Socket} ->
            done
    end.
```

### UDP

```erlang
% Server
{ok, Socket} = gen_udp:open(Port, [binary]),
receive
    {udp, Socket, Host, Port, Bin} -> handle(Bin)
end.

% Client
{ok, Socket} = gen_udp:open(0, [binary]),  % 0 = OS assigns port
gen_udp:send(Socket, "hostname", ServerPort, Data),
receive
    {udp, Socket, _, _, Reply} -> Reply
after 2000 ->
    timeout
end.
```

UDP is connectionless and unreliable. Always use a timeout when expecting a reply.

### Broadcasting

```erlang
{ok, Socket} = gen_udp:open(Port, [binary, {broadcast, true}]),
gen_udp:send(Socket, {255,255,255,255}, Port, Data).
```

### Term Serialization Over Network

```erlang
% Send any Erlang term over a binary socket
Bin = term_to_binary(Term),
gen_tcp:send(Socket, Bin),

% Receive and reconstruct
{ok, Bin} = gen_tcp:recv(Socket, 0),
Term = binary_to_term(Bin).
```

Much faster than JSON/XML for Erlang-to-Erlang communication.

---

## 10. Binary Data and Bit Syntax

### Binary Literals

```erlang
<<>>                  % empty binary
<<"hello">>           % UTF-8 string as binary
<<1, 2, 3>>           % byte values
<<X:16, Y:8, Z:1>>   % bit fields
```

### Bit Syntax Pattern Matching

```erlang
% General form: Value:Size/TypeSpecifier
<<R:8, G:8, B:8>> = ColorBin,

% Type specifiers
<<X:32/integer-signed-big>>    % 32-bit signed big-endian integer
<<F:64/float>>                  % 64-bit float
<<Bin:N/binary>>                % N bytes as binary
<<Bin/binary>>                  % rest as binary

% Default: integer, unsigned, big-endian, unit=8
```

### Type Specifiers

| Type | Default |
|------|---------|
| `integer` | yes |
| `float` | |
| `binary` | |
| `bits`/`bitstring` | |
| `bytes` | alias for binary |
| `utf8`, `utf16`, `utf32` | |
| `signed`/`unsigned` | unsigned |
| `big`/`little`/`native` | big |
| `unit:N` | 8 for integer, 1 for bits |

### Binary Comprehensions

```erlang
<< <<X>> || <<X>> <= Bin, X rem 2 =:= 0 >>  % filter even bytes
<< <<(X*2)>> || <<X>> <= Bin >>              % double every byte
```

### Common Binary Operations

```erlang
binary_part(Bin, Start, Length)    % extract sub-binary
split_binary(Bin, N)               % -> {Before, After}
list_to_binary(List)               % convert iolist to binary
binary_to_list(Bin)                % binary to list of integers
iolist_to_binary(IoList)           % flatten iolist to binary
is_binary(X)                       % type check
```

---

## 11. ETS, DETS, and Mnesia

### ETS (In-Memory Tables)

#### Table Types

| Type | Key uniqueness | Ordering |
|------|---------------|----------|
| `set` | Unique (overwrites) | Unordered |
| `ordered_set` | Unique | Sorted by key |
| `bag` | Duplicates allowed | Unordered |
| `duplicate_bag` | Full tuple duplicates | Unordered |

#### Access Types

| Type | Who can write | Who can read |
|------|--------------|--------------|
| `private` | Owner only | Owner only |
| `protected` (default) | Owner only | Any process |
| `public` | Any process | Any process |

#### Core API

```erlang
% Create table
Tab = ets:new(mytable, [set, protected, named_table]),
% Options: set|ordered_set|bag|duplicate_bag, 
%          private|protected|public,
%          named_table (use atom name instead of Tid),
%          {keypos, N} (1-indexed position of key, default 1)

% Insert
ets:insert(Tab, {key, val1, val2}),
ets:insert(Tab, [{k1,v1}, {k2,v2}]),  % list of tuples

% Lookup
ets:lookup(Tab, Key)          % -> list of matching tuples ([] if not found)
ets:member(Tab, Key)          % -> true | false

% Delete
ets:delete(Tab, Key)          % remove by key
ets:delete_object(Tab, Tuple) % remove specific tuple
ets:delete(Tab)               % destroy table

% Match specs / select
ets:match(Tab, Pattern)       % Pattern uses '$1', '$2' as captures
ets:select(Tab, MatchSpec)    % full match spec

% Other
ets:tab2list(Tab)             % all tuples as list (debugging)
ets:info(Tab, size)           % number of objects
ets:tab2file(Tab, "file.ets") % dump to disk
ets:file2tab("file.ets")      % restore from disk
```

#### Performance Notes

- ETS `set` lookup: ~0.7 µs
- ETS `ordered_set` lookup: ~1.8 µs
- Individual operations are atomic; sequences of operations are not.
- ETS tables belong to the creating process; destroyed when owner dies.

#### ETS for Config/Cache

```erlang
% Pattern: protected named_table for read-heavy config
ets:new(config, [set, protected, named_table]),
ets:insert(config, {db_host, "localhost"}),

% Any process can read:
[{db_host, Host}] = ets:lookup(config, db_host).
```

### DETS (Disk-Based ETS)

```erlang
% Open (creates if not exists)
{ok, Tab} = dets:open_file(mytable, [{type, set}]),

% Same API as ETS for insert/lookup/delete
dets:insert(Tab, {key, val}),
[{key, val}] = dets:lookup(Tab, key),
dets:delete(Tab, key),

% Must close explicitly
dets:close(Tab).
% If not closed properly, DETS will auto-repair on next open (slower).
```

- Maximum table size: 2 GB
- Slower than ETS (disk I/O)
- If Erlang crashes without `dets:close`, the file is repaired on next open

### Mnesia (Distributed DBMS)

#### Setup (One-Time)

```erlang
% Create schema (do once, before ever calling mnesia:start())
mnesia:create_schema([node()])          % single node
mnesia:create_schema([node1, node2])    % distributed

% Start Mnesia
mnesia:start()
```

#### Table Definition

```erlang
-record(employee, {empno, name, salary, dept}).

% Create table
mnesia:create_table(employee, [
    {attributes, record_info(fields, employee)},
    {ram_copies, [node()]},           % in-memory, fast, transient
    %{disc_copies, [node()]},         % RAM+disk, survives crash
    %{disc_only_copies, [node()]},    % disk only, slow but large
    {type, set}                        % or bag
]).
```

#### Storage Types

| Type | Speed | Survives crash | Notes |
|------|-------|----------------|-------|
| `ram_copies` | Fast | No | Data lost on restart |
| `disc_copies` | Medium | Yes | Copies to disk asynchronously |
| `disc_only_copies` | Slow | Yes | Only disk, for large tables |

#### CRUD Operations (inside transactions)

```erlang
% Write
mnesia:write(#employee{empno=1, name="Joe", salary=100, dept=it}),

% Read by key
mnesia:read({employee, 1}),

% Delete by key
mnesia:delete({employee, 1}),

% Delete object
mnesia:delete_object(#employee{empno=1, _=_}),
```

#### QLC Queries

```erlang
-include_lib("stdlib/include/qlc.hrl").

% Simple query
Q = qlc:q([X || X <- mnesia:table(employee),
                X#employee.salary > 50]),
qlc:e(Q).

% With join
Q = qlc:q([{E#employee.name, D#dept.name} ||
           E <- mnesia:table(employee),
           D <- mnesia:table(dept),
           E#employee.dept =:= D#dept.id]).
```

#### Transactions

```erlang
F = fun() ->
    mnesia:write(Row),
    mnesia:delete(Oid),
    qlc:e(Q)
end,
{atomic, Result} = mnesia:transaction(F).
% Returns {atomic, Val} | {aborted, Reason}

% Manual abort
mnesia:abort(Reason).
```

Rules:
- Transaction fun may be retried arbitrarily many times on contention.
- Do not put side effects (I/O, message sends) inside a transaction fun.
- Transactions use pessimistic locking.

#### Dirty Operations (No Transaction)

```erlang
mnesia:dirty_write(Record)
mnesia:dirty_read({Tab, Key})
mnesia:dirty_delete({Tab, Key})
% Faster but not ACID. Use only when acceptable.
```

---

## 12. OTP Behaviors

### Behavior Concept

An OTP behavior separates:
- **Generic component**: concurrency, error handling, hot code upgrade (in OTP library)
- **Specific component**: business logic (in your callback module)

You implement a callback module; the behavior framework calls your callbacks.

### gen_server

#### Full Callback Module Template

```erlang
-module(myserver).
-behaviour(gen_server).

%% Public API
-export([start_link/0, my_call/1, my_cast/1]).

%% gen_server callbacks
-export([init/1, handle_call/3, handle_cast/2, handle_info/2,
         terminate/2, code_change/3]).

-define(SERVER, ?MODULE).
-record(state, {field1, field2}).

%% Public API
start_link() ->
    gen_server:start_link({local, ?SERVER}, ?MODULE, [], []).

my_call(Arg) ->
    gen_server:call(?SERVER, {my_call, Arg}).

my_cast(Arg) ->
    gen_server:cast(?SERVER, {my_cast, Arg}).

%% Callbacks
init([]) ->
    %% process_flag(trap_exit, true) if you want terminate/2 called on stop
    {ok, #state{}}.
    %% Also: {ok, State, Timeout}
    %%        ignore
    %%        {stop, Reason}

handle_call({my_call, Arg}, _From, State) ->
    Reply = do_call(Arg, State),
    {reply, Reply, State}.
    %% Also: {reply, Reply, NewState}
    %%        {noreply, State}
    %%        {stop, Reason, Reply, State}
    %%        {stop, Reason, State}

handle_cast({my_cast, Arg}, State) ->
    NewState = do_cast(Arg, State),
    {noreply, NewState}.
    %% Also: {stop, Reason, State}

handle_info(Info, State) ->
    %% Handles all other messages (e.g., {'EXIT', ...}, {'DOWN', ...}, timer messages)
    {noreply, State}.

terminate(Reason, State) ->
    %% cleanup on shutdown
    ok.

code_change(OldVsn, State, Extra) ->
    %% convert state on hot code upgrade
    {ok, State}.
```

#### Starting Options

```erlang
gen_server:start_link({local, Name}, Mod, Args, Opts)
gen_server:start_link({global, Name}, Mod, Args, Opts)  % distributed name
gen_server:start_link(Mod, Args, Opts)                   % unnamed

gen_server:start(...)  % without link (testing, not supervisor children)
```

#### Calling Options

```erlang
gen_server:call(Name, Request)           % default 5s timeout
gen_server:call(Name, Request, Timeout)  % custom timeout in ms
gen_server:cast(Name, Message)           % async, no reply
```

### gen_event

Decouples event generation from processing. An event manager holds a list of event handler modules.

```erlang
% Start an event manager
{ok, Manager} = gen_event:start_link({local, my_events}),

% Add a handler
gen_event:add_handler(my_events, my_handler, InitArgs),

% Send an event (calls handle_event/2 in all handlers)
gen_event:notify(my_events, Event),
gen_event:sync_notify(my_events, Event),  % synchronous

% Remove handler
gen_event:delete_handler(my_events, my_handler, Args),

% Swap handler (atomic replace)
gen_event:swap_handler(my_events,
    {OldHandler, Args1},
    {NewHandler, Args2}).
```

#### Event Handler Callback Module

```erlang
-module(my_handler).
-behaviour(gen_event).
-export([init/1, handle_event/2, handle_call/2, handle_info/2,
         terminate/2, code_change/3]).

init(Args) -> {ok, State}.

handle_event(Event, State) ->
    do_something(Event),
    {ok, NewState}.
    %% Also: remove_handler | {swap_handler, Args1, NewHandler, Args2}

handle_call(Query, State) ->
    {ok, Reply, NewState}.

terminate(Reason, State) -> ok.
```

### Error Logger

#### Programmer API

```erlang
error_logger:error_msg("Error: ~p~n", [Reason])
error_logger:error_report([{type, my_error}, {reason, R}])
error_logger:warning_msg("Warning: ~p~n", [W])
error_logger:info_msg("Info: ~p~n", [I])
```

#### Rotating Log Configuration File (elog.config)

```erlang
[{sasl, [
    {sasl_error_logger, false},
    {error_logger_mf_dir, "/var/log/myapp"},
    {error_logger_mf_maxbytes, 10485760},   % 10 MB
    {error_logger_mf_maxfiles, 5}           % keep 5 files
]}].
```

Start with rotating log:
```bash
erl -boot start_sasl -config elog.config
```

#### rb (Report Browser)

```erlang
rb:start([{max, 20}])   % start report browser, load last 20 reports
rb:list()               % list all reports
rb:show(N)              % show report N
rb:grep("pattern")      % search reports
rb:stop()
```

#### Alarm Management

```erlang
alarm_handler:set_alarm({AlarmId, AlarmDescription})
alarm_handler:clear_alarm(AlarmId)

% Install custom alarm handler
gen_event:swap_handler(alarm_handler,
    {alarm_handler, swap},
    {my_alarm_handler, InitArgs}).
```

Custom alarm handler callbacks: `init/1`, `handle_event({set_alarm, Alarm}, State)`, `handle_event({clear_alarm, Id}, State)`, etc.

---

## 13. OTP Supervision and Applications

### Supervisor Behavior

#### Supervisor Callback Module

```erlang
-module(my_supervisor).
-behaviour(supervisor).
-export([start_link/0, init/1]).

start_link() ->
    supervisor:start_link({local, ?MODULE}, ?MODULE, []).

init([]) ->
    SupFlags = {RestartStrategy, MaxRestarts, TimeSecs},
    Children = [ChildSpec1, ChildSpec2],
    {ok, {SupFlags, Children}}.
```

#### Restart Strategies

| Strategy | Behavior |
|----------|----------|
| `one_for_one` | Only the crashed child is restarted |
| `one_for_all` | All children are killed and restarted when one dies |
| `rest_for_one` | Children after the crashed one (in order) are also restarted |
| `simple_one_for_one` | Dynamically added children, all same spec |

#### Restart Frequency

`{RestartStrategy, MaxRestarts, TimeSecs}` — if more than `MaxRestarts` occur within `TimeSecs` seconds, the supervisor terminates all workers and itself.

#### Child Specification

```erlang
{Tag, {Mod, Func, ArgList}, Restart, Shutdown, Type, [Module]}
```

| Field | Values | Meaning |
|-------|--------|---------|
| `Tag` | any atom | Identifier |
| `{Mod, Func, ArgList}` | MFA | How to start child |
| `Restart` | `permanent` | Always restart |
| | `transient` | Restart only on non-normal exit |
| | `temporary` | Never restart |
| `Shutdown` | integer ms | Graceful termination timeout |
| | `brutal_kill` | Immediate kill |
| | `infinity` | For supervisors |
| `Type` | `worker` or `supervisor` | Child type |
| `[Module]` | list of modules | For code upgrade |

#### Example Supervisor

```erlang
init([]) ->
    {ok, {{one_for_one, 3, 10},
          [{server1,
            {area_server, start_link, []},
            permanent, 10000, worker, [area_server]},
           {server2,
            {prime_server, start_link, []},
            permanent, 10000, worker, [prime_server]}
          ]}}.
```

#### Starting Supervisor (for Testing)

```erlang
% Unlinked from shell (for testing — supervisor survives shell crash)
{ok, Pid} = supervisor:start_link({local, my_sup}, my_sup, []),
unlink(Pid).
```

#### Dynamic Child Management

```erlang
supervisor:start_child(SuperPid, ChildSpec)
supervisor:terminate_child(SuperPid, ChildId)
supervisor:delete_child(SuperPid, ChildId)
supervisor:which_children(SuperPid)
```

### OTP Application

#### Application Resource File (.app)

```erlang
{application, myapp,
 [{description, "My Application"},
  {vsn, "1.0.0"},
  {modules, [myapp, myapp_app, myapp_sup, myserver]},
  {registered, [myserver, my_sup]},
  {applications, [kernel, stdlib]},   % dependencies
  {mod, {myapp_app, []}},             % application callback module
  {start_phases, []}
 ]}.
```

#### Application Callback Module

```erlang
-module(myapp_app).
-behaviour(application).
-export([start/2, stop/1]).

start(_Type, StartArgs) ->
    myapp_sup:start_link(StartArgs).

stop(_State) ->
    ok.
```

#### Application Lifecycle

```erlang
application:load(myapp)              % load code, don't start
application:loaded_applications()    % list loaded apps
application:start(myapp)             % start (also starts dependencies)
application:stop(myapp)              % stop gracefully
application:unload(myapp)            % unload code
init:stop()                          % stop all applications and halt VM
```

#### Startup Sequence

When `application:start(myapp)` is called:
1. Application controller reads `myapp.app`
2. Calls `myapp_app:start/2`
3. Which calls supervisor `start_link/1`
4. Supervisor `init/1` returns child specs
5. Supervisor starts each worker process

#### File System Layout (OTP Convention)

```
myapp/
  ebin/          % compiled .beam files and myapp.app
  src/           % source .erl files
  include/       % .hrl header files
  priv/          % private data, port drivers
  doc/           % documentation
  Makefile
  rebar.config
```

---

## 14. Performance and Multicore

### SMP Configuration

```bash
erl -smp +S N    # run with N schedulers (default = number of logical CPUs)
```

Each scheduler is a native OS thread running an Erlang virtual machine. Erlang processes are distributed across schedulers.

### Multicore Rules

1. **Use many processes** — more than the number of CPUs; statistical load balancing works best with many.
2. **Avoid side effects** — no shared mutable state; no shared public ETS tables.
3. **Avoid sequential bottlenecks** — registered process = potential bottleneck; minimize serialization.
4. **Small messages, big computations** — message passing overhead is significant; only worth parallelizing CPU-bound work.

### pmap (Parallel Map)

```erlang
pmap(F, L) ->
    S = self(),
    Ref = erlang:make_ref(),
    Pids = lists:map(fun(I) ->
        spawn(fun() -> do_f(S, Ref, F, I) end)
    end, L),
    gather(Pids, Ref).

do_f(Parent, Ref, F, I) ->
    Parent ! {self(), Ref, (catch F(I))}.

gather([Pid|T], Ref) ->
    receive
        {Pid, Ref, Ret} -> [Ret|gather(T, Ref)]
    end;
gather([], _) -> [].
```

Use when:
- The computation `F(X)` is CPU-bound and takes significantly longer than spawning a process.
- Side effects are acceptable within each parallel computation (note: process dictionary changes in spawned processes do NOT affect the caller).

Do not use when:
- `F(X)` is trivial (overhead exceeds gain).
- `L` is very long (creates too many processes — use bounded `pmap` instead).
- `F(X)` has shared-state side effects.

### mapreduce

```erlang
% F1(Pid, X): mapping function — sends {Key, Value} messages to Pid, then terminates
% F2(Key, [Value], Acc0): reduction function — fold over collected {Key, [Val]} pairs
% L: list of inputs for F1

Result = phofs:mapreduce(F1, F2, Acc0, L).
```

Implementation overview:
1. `mapreduce` spawns a reduce process.
2. Reduce process spawns one mapping process per element of `L` (linked, with `trap_exit`).
3. Mapping processes send `{Key, Val}` messages to reduce process.
4. Reduce process accumulates results in a dict, counting EXIT signals.
5. When all mapping processes have exited, fold `F2` over the dict.

### Sequential Bottleneck Patterns

- Single registered server receiving all requests = bottleneck.
- Fix: pool of servers + load balancer, or partitioned data approach.
- Example: ticket system with two agencies (odd/even ticket numbers) eliminates single-agency bottleneck.

### Profiling

```erlang
% Lightweight call count profiling (5-10% overhead)
cprof:start(),
... run code ...,
cprof:pause(),
cprof:analyse(Module).
cprof:stop().

% Heavy per-function time profiling
fprof:apply(Mod, Func, Args),
fprof:profile(),
fprof:analyse([totals, {dest, "fprof.analysis"}]).

% Erlang tracer (lowest level)
erlang:trace(Pid, true, [call, return_to]),
erlang:trace_pattern({Mod, '_', '_'}, true, [local]).

% dbg (higher-level tracing)
dbg:tracer(),
dbg:p(all, c),
dbg:tpl(mymod, myf, dbg:fun2ms(fun(_) -> return_trace() end)).
```

---

## 15. Programming Idioms

### Middle Man / Protocol Adapter Pattern

Interpose a process between external protocol (HTTP, FTP, TCP) and internal Erlang server. The middle man:
- Parses incoming bytes into Erlang messages
- Translates outgoing Erlang messages to wire format

Benefit: server code only deals with clean Erlang terms; protocol details isolated in middle man.

```erlang
% Middle man loop
loop(Socket, ServerPid) ->
    receive
        {tcp, Socket, Bin} ->
            Term = parse_protocol(Bin),
            ServerPid ! {chan, self(), Term},
            loop(Socket, ServerPid);
        {tcp_closed, Socket} ->
            ServerPid ! {chan_closed, self()};
        {send, Term} ->
            gen_tcp:send(Socket, encode_protocol(Term)),
            loop(Socket, ServerPid)
    end.
```

### Tuple Modules (Stateful Modules)

When `X` is a tuple `{Mod, P1, P2, ...}`, calling `X:Func(A1, A2)` invokes `Mod:Func(A1, A2, X)`.

```erlang
-module(counter).
-export([bump/2, read/1]).

bump(N, {counter, K}) -> {counter, N + K}.
read({counter, N}) -> N.

% Usage:
C = {counter, 0},
C1 = C:bump(5),     % -> {counter, 5}
C1:read().          % -> 5
```

### Adapter Pattern

Provide a uniform interface over multiple dissimilar modules:

```erlang
-module(adapter_db).
-export([new/1, store/3, lookup/2]).

new(dict) -> {?MODULE, dict, dict:new()};
new(lists) -> {?MODULE, list, []}.

store(Key, Val, {_, dict, D}) ->
    {?MODULE, dict, dict:store(Key, Val, D)};
store(Key, Val, {_, list, L}) ->
    {?MODULE, list, lists:keystore(Key, 1, L, {Key,Val})}.

lookup(Key, {_, dict, D}) -> dict:find(Key, D);
lookup(Key, {_, list, L}) ->
    case lists:keysearch(Key, 1, L) of
        {value, {Key,Val}} -> {ok, Val};
        false -> error
    end.
```

### Intentional Programming

Name functions to precisely express programmer intent. Example from `dict`:

```erlang
dict:fetch(Key, Dict)     % must exist — crashes if not found (error)
dict:find(Key, Dict)      % might exist — returns {ok,V} | error
dict:is_key(Key, Dict)    % testing presence only — returns boolean
```

Avoid one function that serves three semantic roles. Each use case deserves its own function name.

### Encrypted/Compressed Term Transfer

```erlang
send1(Term) -> encrypt(compress(term_to_binary(Term))).
receive1(Bin) -> binary_to_term(decompress(decrypt(Bin))).

% Mobile code over network
send_code(Mod, Func, Args) ->
    encrypt(compress(term_to_binary({Mod, Func, Args}))).
receive_code(Bin) ->
    {Mod, Func, Args} = binary_to_term(decompress(decrypt(Bin))),
    apply(Mod, Func, Args).
```

### TF-IDF / Cosine Similarity (Document Similarity)

**Term Frequency (TF)**: occurrences of word in document / total words in document.

**Inverse Document Frequency (IDF)**: `log(TotalDocs / (DocsContainingWord + 1))`.

**TF*IDF weight**: `TF * IDF`. High value = word is characteristic of this document.

**Cosine similarity** of two keyword vectors `K1`, `K2`:
```
sim = CrossProduct(K1, K2) / (norm(K1) * norm(K2))
CrossProduct = sum of (w1_i * w2_i) for shared keys i
norm = sqrt(sum of w_i^2)
```

Result: 0.0 = no similarity, 1.0 = identical.

---

## 16. Third-Party Tooling: Rebar and Cowboy

### Rebar

Rebar is the standard build tool for Erlang projects.

#### Project Setup

```bash
rebar create-app appid=myapp    # creates src/myapp.app.src, myapp_app.erl, myapp_sup.erl
rebar compile                   # compile all source files to ebin/
rebar get-deps                  # fetch dependencies listed in rebar.config
rebar clean                     # remove compiled files
```

#### rebar.config

```erlang
{deps, [
    {cowboy, ".*", {git, "git://github.com/extend/cowboy.git", "master"}},
    {bitcask, ".*", {git, "git://github.com/basho/bitcask.git", "master"}}
]}.
```

Rebar recursively fetches dependencies' dependencies. Stored in `deps/` subdirectory.

#### Adding Global Dependencies (~/.erlang)

```erlang
Home = os:getenv("HOME"),
Dir = Home ++ "/deps",
{ok, L} = file:list_dir(Dir),
lists:foreach(fun(I) ->
    code:add_path(Dir ++ "/" ++ I ++ "/ebin")
end, L).
```

### Cowboy HTTP Server

Cowboy is a small, fast, configurable HTTP/1.1 and WebSocket server.

#### Starting Cowboy

```erlang
start(Port) ->
    ok = application:start(crypto),
    ok = application:start(ranch),
    ok = application:start(cowboy),
    Dispatch = cowboy_router:compile([
        {'_', [{'_', my_handler, []}]}
    ]),
    cowboy:start_http(my_listener, 10,    % 10 acceptors
        [{port, Port}],
        [{env, [{dispatch, Dispatch}]}]).
```

#### Handler Callbacks

```erlang
-module(my_handler).

init({tcp, http}, Req, _Opts) ->
    {ok, Req, undefined}.

handle(Req, State) ->
    {Path, Req1} = cowboy_req:path(Req),
    Response = get_response(Path),
    {ok, Req2} = cowboy_req:reply(200, [], Response, Req1),
    {ok, Req2, State}.

terminate(_Reason, _Req, _State) -> ok.
```

#### CGI-style Meta-call

```erlang
% URI: /cgi?mod=mymod&func=myfunc, body = JSON
handle1(<<"/cgi">>, Req, State) ->
    {Args, Req1} = cowboy_req:qs_vals(Req),
    {ok, Bin, Req2} = cowboy_req:body(Req1),
    Val = mochijson2:decode(Bin),
    Response = call(Args, Val),
    Json = mochijson2:encode(Response),
    {ok, Req3} = cowboy_req:reply(200, [], Json, Req2),
    {ok, Req3, State}.

call([{<<"mod">>, MB}, {<<"func">>, FB}], X) ->
    Mod = list_to_atom(binary_to_list(MB)),
    Func = list_to_atom(binary_to_list(FB)),
    apply(Mod, Func, [X]).
```

#### Starting from Command Line

```erlang
start_from_shell([PortAtom]) ->
    Port = list_to_integer(atom_to_list(PortAtom)),
    start(Port).
```

```bash
erl -s mymod start_from_shell 5000
```

#### Bitcask (Persistent Key-Value Store)

```erlang
Handle = bitcask:open("mydb", [read_write]),
bitcask:put(Handle, <<"key">>, term_to_binary(Value)),
case bitcask:get(Handle, <<"key">>) of
    not_found  -> default;
    {ok, Bin}  -> binary_to_term(Bin)
end,
bitcask:close(Handle).
```

Keys and values must be binaries. Use `term_to_binary/1` to store Erlang terms.

---

## 17. OTP Templates

### gen_server Template

```erlang
-module(MODULENAME).
-behaviour(gen_server).

-export([start_link/0]).
-export([init/1, handle_call/3, handle_cast/2, handle_info/2,
         terminate/2, code_change/3]).

-define(SERVER, ?MODULE).
-record(state, {}).

start_link() ->
    gen_server:start_link({local, ?SERVER}, ?MODULE, [], []).

init([]) ->
    {ok, #state{}}.

handle_call(_Request, _From, State) ->
    Reply = ok,
    {reply, Reply, State}.

handle_cast(_Msg, State) ->
    {noreply, State}.

handle_info(_Info, State) ->
    {noreply, State}.

terminate(_Reason, _State) ->
    ok.

code_change(_OldVsn, State, _Extra) ->
    {ok, State}.
```

### Supervisor Template

```erlang
-module(MODULENAME).
-behaviour(supervisor).

-export([start_link/0, init/1]).
-define(SERVER, ?MODULE).

start_link() ->
    supervisor:start_link({local, ?SERVER}, ?MODULE, []).

init([]) ->
    RestartStrategy = one_for_one,
    MaxRestarts = 1000,
    MaxSecondsBetweenRestarts = 3600,
    SupFlags = {RestartStrategy, MaxRestarts, MaxSecondsBetweenRestarts},

    Restart = permanent,
    Shutdown = 2000,
    Type = worker,

    AChild = {'AName', {'AModule', start_link, []},
              Restart, Shutdown, Type, ['AModule']},

    {ok, {SupFlags, [AChild]}}.
```

### Application Template

```erlang
-module(MODULENAME).
-behaviour(application).

-export([start/2, stop/1]).

start(_StartType, _StartArgs) ->
    case 'TopSupervisor':start_link() of
        {ok, Pid} -> {ok, Pid};
        Error     -> Error
    end.

stop(_State) ->
    ok.
```

### Application Resource File Template

```erlang
{application, APPNAME,
 [{description, "Description"},
  {vsn, "1.0.0"},
  {modules, [APPNAME, APPNAME_app, APPNAME_sup, WORKER]},
  {registered, [WORKER, APPNAME_sup]},
  {applications, [kernel, stdlib]},
  {mod, {APPNAME_app, []}},
  {start_phases, []}
 ]}.
```

---

## 18. Socket Application: lib_chan

`lib_chan` provides authenticated Erlang-term communication over TCP. Components:

| Module | Role |
|--------|------|
| `lib_chan` | Public API |
| `lib_chan_mm` | Middle man: TCP↔Erlang term translation |
| `lib_chan_cs` | Connection server: listen, accept, limit connections |
| `lib_chan_auth` | Challenge/response authentication (MD5) |

### Configuration File

```erlang
{port, 2233}.
{service, math, password, "secret", mfa, mod_math, run, []}.
```

### Server Side

```erlang
lib_chan:start_server("./myconfig").
```

### Client Side

```erlang
{ok, MM} = lib_chan:connect("hostname", 2233, math, "secret", {clientarg}),
Reply = lib_chan:rpc(MM, {factorial, 10}),
lib_chan:disconnect(MM).
```

### Server Handler Module (Callback)

```erlang
-module(mod_math).
-export([run/3]).

run(MM, ArgC, ArgS) ->
    loop(MM).

loop(MM) ->
    receive
        {chan, MM, {factorial, N}} ->
            MM ! {send, fac(N)},
            loop(MM);
        {chan_closed, MM} ->
            exit(normal)
    end.
```

Protocol:
- Incoming messages arrive as `{chan, MM, Term}`.
- Send reply: `MM ! {send, Term}`.
- Close channel: `MM ! close`.
- Connection closed by client: `{chan_closed, MM}`.

### Middle Man Protocol

```erlang
% lib_chan_mm loop (simplified)
loop(Socket, Pid) ->
    receive
        {tcp, Socket, Bin} ->
            Pid ! {chan, self(), binary_to_term(Bin)},
            loop(Socket, Pid);
        {tcp_closed, Socket} ->
            Pid ! {chan_closed, self()};
        {send, Term} ->
            gen_tcp:send(Socket, term_to_binary(Term)),
            loop(Socket, Pid);
        close ->
            gen_tcp:close(Socket)
    end.
```

### Authentication Flow

1. Client sends `{startService, ServiceName, ClientArgs}`.
2. Server sends `{challenge, RandomString}`.
3. Client computes `MD5(Challenge ++ SharedSecret)` and sends `{response, Hash}`.
4. Server verifies: `lib_chan_auth:is_response_correct(C, R, Password)`.
5. Server sends `ack` (success) or `authFail` (failure).

---

## 19. Quick-Reference Tables

### Key BIFs (Built-In Functions)

#### Process

| BIF | Description |
|-----|-------------|
| `self()` | Current process Pid |
| `spawn(Fun)` | Spawn process |
| `spawn(M,F,A)` | Spawn by MFA |
| `spawn_link(Fun)` | Spawn and link |
| `spawn_link(M,F,A)` | Spawn by MFA and link |
| `spawn_monitor(Fun)` | Spawn and monitor |
| `link(Pid)` | Create link |
| `unlink(Pid)` | Remove link |
| `monitor(process, Pid)` | Create monitor, returns Ref |
| `demonitor(Ref)` | Remove monitor |
| `demonitor(Ref,[flush])` | Remove monitor and flush |
| `exit(Why)` | Terminate self |
| `exit(Pid, Why)` | Send exit signal to Pid |
| `process_flag(trap_exit, true)` | Become system process |
| `register(Name, Pid)` | Register name |
| `unregister(Name)` | Remove registration |
| `whereis(Name)` | Lookup name |
| `registered()` | All registered names |
| `processes()` | All Pids |
| `process_info(Pid)` | Process info |
| `is_process_alive(Pid)` | Check alive |
| `node()` | Current node name |
| `node(Pid)` | Node of Pid |
| `nodes()` | Connected nodes |

#### Type Checking

| BIF | Tests |
|-----|-------|
| `is_atom(X)` | atom |
| `is_binary(X)` | binary |
| `is_boolean(X)` | true/false |
| `is_float(X)` | float |
| `is_function(X)` | any arity fun |
| `is_function(X,N)` | arity N fun |
| `is_integer(X)` | integer |
| `is_list(X)` | list |
| `is_number(X)` | integer or float |
| `is_pid(X)` | Pid |
| `is_port(X)` | Port |
| `is_record(X,T)` | record of type T |
| `is_reference(X)` | Reference |
| `is_tuple(X)` | tuple |

#### Math

```erlang
abs(X)           round(X)         trunc(X)
math:sqrt(X)     math:pow(X,Y)    math:log(X)
math:sin(X)      math:cos(X)      math:pi()
erlang:max(A,B)  erlang:min(A,B)
```

#### Miscellaneous

```erlang
make_ref()           % unique reference
erlang:now()         % {MegaSecs, Secs, MicroSecs} — use os:timestamp/0
os:timestamp()       % {MegaSecs, Secs, MicroSecs}
timer:tc(M,F,A)      % -> {MicrosecondTime, Result}
timer:sleep(Ms)      % sleep N milliseconds
erlang:halt()        % hard stop VM
init:stop()          % graceful stop all applications then VM
```

### lists Module Key Functions

```erlang
lists:append(L1, L2)           % = L1 ++ L2
lists:concat([a, 1, "b"])      % -> "a1b"
lists:delete(Elem, List)       % remove first occurrence
lists:duplicate(N, Elem)       % [Elem, Elem, ...] N times
lists:filter(Fun, List)        % [X || X <- List, Fun(X)]
lists:flatten(List)            % flatten nested lists
lists:foldl(Fun, Acc, List)    % fold left
lists:foldr(Fun, Acc, List)    % fold right
lists:foreach(Fun, List)       % side-effect map, returns ok
lists:keyfind(Key, N, List)    % find tuple by N-th element
lists:keydelete(Key, N, List)  % delete first tuple matching key at pos N
lists:keymember(Key, N, List)  % boolean
lists:keyreplace(Key, N, List, NewTuple)
lists:keysearch(Key, N, List)  % -> {value, Tuple} | false
lists:keysort(N, List)         % sort tuples by N-th element
lists:last(List)               % last element
lists:map(Fun, List)           % transform each element
lists:max(List)                % maximum
lists:member(Elem, List)       % boolean
lists:merge(L1, L2)            % merge two sorted lists
lists:min(List)                % minimum
lists:nth(N, List)             % N-th element (1-indexed)
lists:nthtail(N, List)         % drop first N elements
lists:partition(Fun, List)     % -> {Trues, Falses}
lists:prefix(Prefix, List)     % boolean
lists:reverse(List)            % reverse
lists:sort(List)               % sort
lists:sort(Fun, List)          % sort with comparator
lists:splitwith(Fun, List)     % split at first false
lists:subtract(L1, L2)        % = L1 -- L2
lists:sum(List)                % sum of numbers
lists:takewhile(Fun, List)     % take while predicate true
lists:unzip(List)              % [{A,B}] -> {[A],[B]}
lists:usort(List)              % sort and remove duplicates
lists:zip(L1, L2)              % -> [{A,B}]
lists:zipwith(Fun, L1, L2)     % map over two lists
```

### dict Module Key Functions

```erlang
dict:new()
dict:store(Key, Val, D)
dict:fetch(Key, D)              % crashes if not found
dict:find(Key, D)               % -> {ok, Val} | error
dict:is_key(Key, D)             % boolean
dict:erase(Key, D)
dict:size(D)
dict:to_list(D)                 % -> [{Key, Val}]
dict:from_list(List)
dict:map(Fun, D)                % Fun(Key, Val) -> NewVal
dict:filter(Fun, D)             % Fun(Key, Val) -> bool
dict:fold(Fun, Acc, D)          % Fun(Key, Val, Acc) -> NewAcc
dict:append(Key, Val, D)        % append Val to list at Key
dict:merge(Fun, D1, D2)         % merge, resolve conflicts with Fun
```

### gen_server Return Values Summary

| Callback | Returns | Meaning |
|----------|---------|---------|
| `init/1` | `{ok, State}` | Start successfully |
| | `{ok, State, Timeout}` | Start, trigger timeout after Timeout ms |
| | `ignore` | Do not start |
| | `{stop, Reason}` | Fail to start |
| `handle_call/3` | `{reply, Reply, State}` | Reply and continue |
| | `{reply, Reply, State, Timeout}` | Reply, trigger timeout |
| | `{noreply, State}` | No reply now (use `gen_server:reply/2` later) |
| | `{stop, Reason, Reply, State}` | Reply and stop |
| `handle_cast/2` | `{noreply, State}` | Continue |
| | `{stop, Reason, State}` | Stop |
| `handle_info/2` | Same as handle_cast | |
| `terminate/2` | `ok` | Cleanup done |
| `code_change/3` | `{ok, NewState}` | State converted |

### Supervisor Child Restart Values

| Restart | When restarted |
|---------|----------------|
| `permanent` | Always |
| `transient` | Only on non-normal exit |
| `temporary` | Never |

### Ports: Interfacing with External Programs

```erlang
% Open an OS process as a port
Port = open_port({spawn, "program args"}, [{packet, 2}, binary]),

% Send data to program
Port ! {self(), {command, Data}},

% Receive from program
receive
    {Port, {data, Bin}} -> handle(Bin)
end,

% Close
Port ! {self(), close}.
```

Options:
- `{packet, N}` — N-byte length-prefixed framing
- `{line, N}` — line-delimited
- `binary` — receive as binary (vs list)
- `use_stdio` — use stdin/stdout of program
- `exit_status` — receive `{Port, {exit_status, N}}` on program exit

Ports behave like processes: linkable, registerable, part of supervision tree.

### Common Error Messages Decoded

| Error | Cause |
|-------|-------|
| `{badmatch, Val}` | Pattern match failed; `Val` is actual value |
| `function_clause` | No function clause matched |
| `{case_clause, Val}` | No case clause matched |
| `{badarg, BIF}` | Wrong argument type to BIF |
| `{noproc, Name}` | gen_server call to non-existent process |
| `{timeout, {gen_server, call, ...}}` | gen_server call timeout |
| `{undef, {M,F,A}}` | Undefined function |
| `{exit, normal}` | Process exited normally (not an error) |
| `noconnection` | Remote node disconnected |

### Performance Benchmarks (approximate, circa 2013)

| Operation | Time |
|-----------|------|
| Spawn process | ~1 µs |
| Send message (same node) | ~1 µs |
| ETS set lookup | ~0.7 µs |
| ETS ordered_set lookup | ~1.8 µs |
| gen_server call (same node) | ~10 µs |
| DETS lookup | hundreds of µs |
| file:write_file (small) | ~100 µs |
| term_to_binary (small term) | ~1 µs |

### Erlang Shell Quick Reference

```
q().              halt VM
halt().           hard halt
c(mod).           compile and load module
l(mod).           reload compiled module
f().              forget all bindings
f(X).             forget binding X
b().              list all bindings
i().              list processes
flush().          flush mailbox (print messages)
help().           help
rr("*.hrl").      load record definitions
rd(name,{f}).     define record interactively
```

---

*This reference covers Programming Erlang, Second Edition (Joe Armstrong, Pragmatic Bookshelf, 2013). All code examples are derived from the source text.*
