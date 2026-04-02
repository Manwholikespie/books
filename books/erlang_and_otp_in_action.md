# Erlang and OTP in Action — Operator's Reference

---

## 1. Platform Architecture

### 1.1 ERTS and BEAM

**ERTS** (Erlang Run-Time System) hosts the **BEAM** virtual machine. The BEAM implements an n:m thread model: Erlang processes are scheduled onto a pool of OS threads (one per CPU core by default). Each scheduler runs a native OS thread and executes Erlang process code. Erlang processes are not OS threads; they are cooperatively scheduled lightweight entities managed entirely within the VM.

**Key ERTS properties:**
- Preemptive scheduling: each process gets a reduction budget (~2000 reductions per quantum); the scheduler preempts when budget is exhausted
- Per-process generational copying garbage collector: no global stop-the-world GC; each process has its own heap
- Event-based non-blocking I/O: I/O events do not block scheduler threads
- Initial process stack: ~233 words (adjustable via `spawn_opt`)

### 1.2 Process Model

Every concurrent entity is an Erlang process: lightweight, isolated, communicating only by message passing. Properties:
- Processes are identified by a **pid** (`<node.serial.creation>`)
- Each process has an isolated heap, stack, and mailbox
- No shared memory between processes (within the same node); messages are copied
- Hundreds of thousands of processes can coexist
- Spawning cost: microseconds; initial heap ~233 words on 32-bit, same on 64-bit

**Process communication mechanisms** (design choice taxonomy):

| Mechanism | Erlang choice? | Notes |
| --- | --- | --- |
| Shared memory with locks | No | Mutation + concurrency = bugs |
| Software transactional memory | No | Overhead, contention |
| Futures/promises | No | Implicit synchronization |
| Asynchronous message passing | Yes | Sender never blocks; data copied |

### 1.3 Location Transparency

The `!` send operator is location-transparent: `Pid ! Msg` works identically whether `Pid` is local or remote. All routing information is encoded in the pid. This means distributed programs look syntactically identical to single-node programs.

---

## 2. Erlang Language Essentials

### 2.1 Data Types

| Type | Representation | Notes |
| --- | --- | --- |
| Integer | 1 word (small), 3+ words bignum | Arbitrary precision; small ints 28-bit on 32-bit systems |
| Float | 4 words (32-bit), 3 words (64-bit) | 64-bit IEEE 754, boxed |
| Atom | 1 word (index into atom table) | Max 255 chars; max 1,048,576 atoms; never GC'd |
| Tuple | 2 + N words | Fixed-length; read-only; updates copy entire tuple |
| List cell | 2 words | Singly linked; head + tail pointer; O(N) length |
| Binary (small ≤64 bytes) | heap binary, copied on send | |
| Binary (large >64 bytes) | reference-counted, pointer copied | Stored in shared area; only pointer transferred between processes |
| Pid (local) | 1 word | |
| Pid (remote) | 5 words | |
| Fun | 9-13 words + 1 per captured var | Closure |
| Reference | Globally unique | Created with `make_ref()` |

**Atom table limits:** Hard limit just over 1,000,000 entries. Creating atoms dynamically from untrusted input can exhaust the table and crash the VM. Use `list_to_existing_atom/1` when receiving atoms from external sources.

**String representation:** Lists of character codes. Two words per character. For stored/transmitted text, binaries are 8-16x more space-efficient.

**Memory model for boxed types:** A boxed value (float, bignum, tuple, large binary reference) stores one tagged pointer word wherever it is referenced; the actual data lives on the heap. Only the pointer word is copied when passing boxed values as function arguments or inserting them in structures.

### 2.2 Pattern Matching

Pattern matching serves three distinct roles:
1. **Control flow** — `case`, function clause selection
2. **Variable binding** — first use of variable name
3. **Data decomposition** — extract fields from tuples, lists, records

`=` is the match operator (not assignment). The don't-care pattern `_` matches anything without binding. A failed match raises a `badmatch` exception (or selects next clause in function/case/receive).

**Alias pattern:** `Pattern = Name` or `Name = Pattern` — matches the pattern and simultaneously binds the entire term to the name. Common idiom: `#state{field1=X, field2=Y}=State`.

### 2.3 Single Assignment and Variables

Variables bind once. Rebinding is a compile error. This enables referential transparency: a value bound to a name never changes, no matter what happens elsewhere. Iteration uses **accumulator parameters** and tail recursion instead of mutable loop variables.

### 2.4 Tail Recursion

Last call optimization: if the last action of a function is a call, the current stack frame is reused. Tail-recursive loops consume O(1) stack. Body-recursive loops consume O(N) stack.

**The `++` trap:** `lists:append` (the `++` operator) copies the left operand for every call. Building a list by repeatedly appending to the right is O(N²). The correct pattern: build lists left-to-right by prepending, then `lists:reverse/1` at the end.

**`length/1` is O(N):** Traverses the full list. Don't call it in guards or frequently on large lists. Pattern match on `[]` vs `[_|_]` to test emptiness in O(1).

### 2.5 Key BIFs and Operators

| BIF/Op | Complexity | Notes |
| --- | --- | --- |
| `length(L)` | O(N) | Traverses list |
| `size(T)` | O(1) | Works on tuples and binaries; prefer `tuple_size/1`, `byte_size/1`, `bit_size/1` |
| `++` | O(length of left) | Copies left operand |
| `--` | O(N×M) | Quadratic; use `ordsets:subtract/2` if order unimportant |
| `list_to_atom/1` | adds to atom table | Never garbage collected; avoid from untrusted input |
| `term_to_binary/1` | proportional to term size | External term format encoding |
| `apply/3` | 6-10x slower than local call | Prefer `Mod:Func(Args...)` when arity known |

**Function call speed ranking:**
1. Local call: `foo()` — fastest
2. Known remote: `bar:foo()` — nearly as fast
3. Fun application: `F()` — 2-3x slower
4. Unknown remote: `Mod:Func()` — ~3x slower
5. Meta-call: `apply(Mod,Func,Args)` — 6-10x slower

### 2.6 Bit Syntax

```erlang
<<Data:Size/TypeSpecifiers, ...>>
```

Types: `integer` (default), `float`, `binary`, `bitstring`, `utf8`, `utf16`, `utf32`.
Specifiers: `signed`/`unsigned`, `big`/`little`/`native`.

Used for both construction and decomposition of binary data. Compile with `bin_opt_info` to see whether binary patterns are optimized.

### 2.7 List Comprehensions

```erlang
[Expr || Pattern <- List, Guard, ...]
```

Equivalent to a `map`+`filter` over a list. Efficient for building new lists from existing ones. QLC extends this syntax to database-like query processing over ETS and Mnesia tables.

### 2.8 Records

Records are syntactic sugar for tagged tuples. `#name{field=Value}` compiles to a tuple. Updating one field creates an entirely new tuple (all N+1 words written). Record field access is O(1). The `record_info(fields, RecordName)` pseudo-function (compile-time only) returns the list of field name atoms.

---

## 3. OTP Behaviours

A behaviour splits a component into:
- **Container** — generic reusable process loop (provided by OTP)
- **Interface** — callback specification
- **Implementation** — application-specific callback module

The `-behaviour(Name).` declaration triggers compiler warnings if any required callbacks are missing.

### 3.1 gen_server

The most fundamental OTP behaviour. Encapsulates a server loop with request/reply and fire-and-forget messaging.

**Callback interface:**

| Callback | Triggered by | Return values |
| --- | --- | --- |
| `init(Args)` | `start_link` | `{ok, State}` \| `{ok, State, Timeout}` \| `{stop, Reason}` |
| `handle_call(Request, From, State)` | `gen_server:call/2,3` | `{reply, Reply, State}` \| `{noreply, State}` \| `{stop, Reason, Reply, State}` |
| `handle_cast(Request, State)` | `gen_server:cast/2` | `{noreply, State}` \| `{stop, Reason, State}` |
| `handle_info(Info, State)` | Any message not via call/cast (including `timeout`, port messages, `tcp` socket messages) | `{noreply, State}` \| `{stop, Reason, State}` |
| `terminate(Reason, State)` | On shutdown | Any (return ignored) |
| `code_change(OldVsn, State, Extra)` | Hot code upgrade | `{ok, NewState}` |

**Library functions:**

| Library call | Triggers callback |
| --- | --- |
| `gen_server:start_link({local,Name}, Mod, Args, Opts)` | `Mod:init(Args)` |
| `gen_server:call(Server, Request)` | `handle_call/3` |
| `gen_server:cast(Server, Request)` | `handle_cast/2` |
| Any other message in mailbox | `handle_info/2` |

**Zero-timeout trick:** Returning `{ok, State, 0}` from `init/1` causes an immediate timeout, triggering `handle_info(timeout, State)` without holding up the caller. Used to defer blocking work (e.g., `gen_tcp:accept/1`) past process startup.

**Deadlock avoidance:** Never use `gen_server:call/2` from within a `gen_server` callback to call another server that might synchronously call back. Use `gen_server:cast/2` for inter-server communication.

**Canonical module layout:**

| Section | Contents |
| --- | --- |
| Header | `-module`, `-behaviour`, `-export`, macros, `-record` |
| API | Public functions — wrappers around `gen_server:call/cast` |
| Behaviour callbacks | `init`, `handle_call`, `handle_cast`, `handle_info`, `terminate`, `code_change` |
| Internal functions | Private helper functions |

### 3.2 gen_event

An event manager process that hosts multiple handler modules. Handlers are added and removed dynamically without restarting the manager.

**Key differences from gen_server:**
- One manager process; multiple handler implementations
- `handle_event/2` replaces `handle_cast/2` — no per-handler process, handlers share manager's heap
- Handlers can be added via `gen_event:add_handler(Manager, HandlerMod, Args)`
- `gen_event:notify/2` — asynchronous event posting
- `gen_event:sync_notify/2` — synchronous (blocks until all handlers have processed)
- A handler returning `remove_handler` from any callback is unregistered

**Failure isolation:** A crash in one handler removes only that handler; other handlers and the manager continue. Handlers that crash are logged but don't crash the manager.

**Standard usage:** OTP's `error_logger` is a `gen_event` manager. The `sasl` application installs handlers for crash reports and progress reports.

### 3.3 supervisor

Supervisors monitor child processes and restart them according to a strategy.

**Child specification format:**
```erlang
{ID, {Module, Function, Args}, Restart, Shutdown, Type, [Modules]}
```

| Field | Values | Meaning |
| --- | --- | --- |
| `ID` | any term | Identifier for child in supervisor |
| `{M,F,A}` | MFA | How to start the child |
| `Restart` | `permanent` \| `temporary` \| `transient` | When to restart |
| `Shutdown` | integer (ms) \| `brutal_kill` \| `infinity` | How to stop the child |
| `Type` | `worker` \| `supervisor` | For `rest_for_one` and introspection |
| `[Modules]` | list of modules | For hot code upgrade support |

**Restart types:**

| Type | Restarted on abnormal exit | Restarted on normal exit |
| --- | --- | --- |
| `permanent` | Yes | Yes |
| `transient` | Yes | No |
| `temporary` | No | No |

**Shutdown types:**
- Integer N: send `shutdown` signal, wait N ms, then `kill`
- `brutal_kill`: immediate `kill`
- `infinity`: wait indefinitely (use for supervisor children)

**Restart strategies:**

| Strategy | Restarts | Use case |
| --- | --- | --- |
| `one_for_one` | Only failed child | Independent children |
| `one_for_all` | All children | Tightly coupled; any failure invalidates state of others |
| `rest_for_one` | Failed child + all started after it | Pipeline: later children depend on earlier |
| `simple_one_for_one` | One type of child, dynamically spawned | Factory pattern; worker pools |

**Restart frequency:** `{Max, Within}` — if more than `Max` restarts occur within `Within` seconds, the supervisor itself terminates with reason `shutdown`.

**Supervision tree design principle:** Supervisors should contain no application logic. All logic belongs in workers. Keep supervisors simple and highly reliable.

### 3.4 application

**OTP application directory structure:**

| Subdirectory | Contents |
| --- | --- |
| `src/` | Erlang source files |
| `ebin/` | Compiled `.beam` files; the `.app` file |
| `include/` | Header files (`.hrl`) |
| `priv/` | Private executables, ports, Java `.class`/`.jar` files |
| `doc/` | Documentation |
| `c_src/` | C source for ports/NIFs |
| `java_src/` | Java source for Jinterface nodes |

**`.app` file format:**
```erlang
{application, Name,
 [{description, "String"},
  {vsn, "Version"},
  {modules, [Mod1, Mod2, ...]},
  {registered, [RegisteredNames]},
  {applications, [kernel, stdlib, ...]},  % dependencies
  {mod, {AppMod, StartArgs}}              % for active applications
 ]}.
```

**Application start types:**
- `application:start(App)` — temporary: termination does not affect runtime
- `application:start(App, permanent)` — termination shuts down entire runtime
- `application:start(App, transient)` — behaves like permanent for normal OTP applications

**Application controller:** Registered as `application_controller` (PID `<0.6.0>`). One per runtime system. Loads `.app` files, checks dependencies, spawns application master processes.

**Dependency transitivity:** If A depends on B and B depends on C, the release must include all three. Transitive dependencies must be listed explicitly in the `.rel` file.

---

## 4. OTP Application Architecture Patterns

### 4.1 Simple Cache Architecture (Reference Implementation)

```
simple_cache (API module)
    |
    +-- sc_app (application behaviour)
    |
    +-- sc_sup (root supervisor, one_for_one)
            |
            +-- sc_element_sup (simple_one_for_one supervisor)
            |       |
            |       +-- sc_element (gen_server, one per key)
            |               stores: Value, LeaseTime, LeaseTimer
            |
            +-- sc_event (gen_event manager)
                    |
                    +-- sc_event_logger (optional handler)

sc_store: ETS/Mnesia table mapping Key -> Pid
```

**Module responsibilities:**

| Module | Role |
| --- | --- |
| `simple_cache` | Public API: `insert/2`, `lookup/1`, `delete/1` |
| `sc_app` | Application behaviour; calls `sc_store:init/0`, starts supervision tree |
| `sc_sup` | Root one_for_one supervisor; static children: `sc_element_sup` + `sc_event` |
| `sc_element_sup` | `simple_one_for_one` factory for `sc_element` processes |
| `sc_element` | `gen_server`; holds one value with lease timer; exits normally when lease expires |
| `sc_store` | Encapsulates key→pid storage (ETS or Mnesia) |
| `sc_event` | `gen_event` manager; publishes lookup/create/replace/delete events |

**Lease timer pattern:**
```erlang
init([Value, LeaseTime]) ->
    Timer = erlang:send_after(LeaseTime, self(), timeout),
    {ok, #state{value=Value, timer=Timer}}.

handle_info(timeout, State) ->
    {stop, normal, State}.  % let-it-crash: normal exit is not restarted
```

### 4.2 TCP Server Pattern (simple_one_for_one)

**Problem:** Accept N simultaneous TCP connections efficiently.

**Solution:** `simple_one_for_one` supervisor as a process factory. One handler waits on `gen_tcp:accept/1`. On accept, immediately spawns a clone via `ti_sup:start_child()`, then handles the accepted connection. Clone takes over listening.

```
ti_app (opens ListenSocket)
    |
    +-- ti_sup (simple_one_for_one)
            |
            +-- ti_server (gen_server)
                    init: stores ListenSocket, returns {ok,S,0}
                    handle_info(timeout,...): blocks on accept()
                    on accept: spawn clone, switch to connection handling
```

**Active vs. passive socket modes:**

| Mode | Data delivery | Flow control | Use case |
| --- | --- | --- | --- |
| `{active, true}` | Messages automatically sent | None (OOM risk) | Low-traffic or trusted clients |
| `{active, false}` | Must call `gen_tcp:recv/2,3` explicitly | Full TCP flow control | High-volume or untrusted clients |
| `{active, once}` | One message delivered, then auto-reverts to passive | Per-message re-arming | Production HTTP servers; balanced control |

**`{active, once}` loop pattern:**
```erlang
loop(Socket) ->
    inet:setopts(Socket, [{active, once}]),
    receive
        {tcp, Socket, Data} -> handle(Data), loop(Socket);
        {tcp_closed, _}     -> ok
    end.
```

### 4.3 Custom Behaviour Pattern

To define a new behaviour `my_behaviour`:
1. Export `behaviour_info(callbacks)` returning `[{FuncName, Arity}, ...]`
2. The container module calls callback module functions explicitly: `Mod:handle_event(...)`
3. Implementations declare `-behaviour(my_behaviour).`

```erlang
behaviour_info(callbacks) ->
    [{init,1},{get,3},{put,4},{delete,3},{other_methods,4}];
behaviour_info(_) ->
    undefined.
```

---

## 5. Error Handling and Fault Tolerance

### 5.1 Process Links and Monitors

**Link:** Bidirectional; either end dying sends an exit signal to the other. `link(Pid)` / `spawn_link(Fun)`.

**Exit signals:** When a linked process dies, the runtime sends `{'EXIT', Pid, Reason}` to all linked processes. If `Reason =/= normal`, the receiving process dies with the same reason — unless it is a **system process**.

**System process:** A process that has called `process_flag(trap_exit, true)`. It receives exit signals as ordinary messages instead of dying.

**Monitor:** Unidirectional. `erlang:monitor(process, Pid)` returns a `Ref`. When the monitored process dies, sends `{'DOWN', Ref, process, Pid, Reason}` to the monitoring process. No reciprocal effect.

**Supervisors are system processes:** They trap exits to detect child deaths and apply restart strategies.

### 5.2 Let-It-Crash Philosophy

Do not write defensive code for unexpected errors. Let the process crash; rely on the supervisor to restart it in a known-good state. Write defensive code only for expected error cases (e.g., user input validation). Match against `{ok, Value}` to assert successful operations; the resulting `badmatch` on failure is intentional.

### 5.3 Failure Modes and Recovery

**Normal exit:** `exit(normal)` or function returns. No exit signal to linked processes. `temporary` children are not restarted.

**Abnormal exit:** Any reason other than `normal`. Exit signals propagate. `permanent` and `transient` children are restarted.

**Supervisor restart frequency:** `{Max, Within}` throttle prevents restart loops. When exceeded, the supervisor itself terminates, propagating failure upward.

**`proc_lib:spawn/1`:** Use instead of `spawn/1` for non-OTP processes that should generate SASL crash reports.

---

## 6. ETS (Erlang Term Storage)

In-memory hash table (or ordered tree) owned by a process. Survives process death if named. Not garbage collected.

**Table types:**

| Type | Key uniqueness | Implementation |
| --- | --- | --- |
| `set` (default) | Unique | Hash table |
| `ordered_set` | Unique | AVL tree; ordered iteration possible |
| `bag` | Non-unique keys; unique full records | Hash table |
| `duplicate_bag` | Duplicate full records allowed | Hash table |

**Access controls:** `public` (any process), `protected` (only owner writes; any reads), `private` (owner only).

**`named_table` option:** Registers the table under an atom name, surviving owner process restarts.

**Match patterns:**
- `'_'` — matches anything; no binding
- `'$1'`, `'$2'`, ... — capture variables in match specifications
- `'$_'` — entire matching record
- `'$$'` — all bound variables

**Key operations:** `ets:new/2`, `ets:insert/2`, `ets:lookup/2`, `ets:delete/2`, `ets:match_delete/2`, `ets:tab2list/1`.

---

## 7. Logging (error_logger and SASL)

### 7.1 error_logger Events

| Function | Event tag | Use |
| --- | --- | --- |
| `error_logger:error_msg(Fmt, Args)` | `error` | Errors |
| `error_logger:warning_msg(Fmt, Args)` | `warning_msg` | Warnings |
| `error_logger:info_msg(Fmt, Args)` | `info_msg` | Informational |
| `error_logger:error_report(Report)` | `error_report` | Structured error data |
| `error_logger:info_report(Report)` | `info_report` | Structured info data |

**Event message format:** `{EventType, GroupLeader, {Pid, Format, Data}}`

**SASL application:** Adds `crash_report` and `progress_report` handlers to `error_logger`. Required for proper OTP behaviour startup/shutdown logging. Add to `.app` dependencies.

### 7.2 Custom Event Streams

Pattern: declare a named `gen_event` manager module (e.g., `sc_event`) with convenience functions:
```erlang
notify(Event) ->
    gen_event:notify(?SERVER, Event).

add_handler(Handler, Args) ->
    gen_event:add_handler(?SERVER, Handler, Args).
```

Events are typed tuples: `{lookup, Key}`, `{create, {Key, Value}}`, `{replace, {Key, Value}}`, `{delete, Key}`.

**Integration:** Start `sc_event` as a child of the root supervisor (alongside element supervisor). Instrument API functions to call `sc_event:notify/1` at appropriate points. Subscribe by calling `gen_event:add_handler/3`.

---

## 8. Distributed Erlang

### 8.1 Core Distribution Primitives

**Node:** An Erlang VM running in distributed mode. Name format: `nodename@hostname`. Start with `-name` (FQDN) or `-sname` (short, same subnet only). Cannot mix long and short names in a cluster.

**Starting a node:**
```
erl -name simple_cache       % long names (requires working DNS)
erl -sname simple_cache      % short names (same subnet)
```

**Cluster:** Fully connected network of nodes. Connecting A to B and B to C automatically connects A to C. Communication overhead grows quadratically with node count; practical limit: a few dozen nodes.

**EPMD** (Erlang Port Mapper Daemon): Runs on each host (TCP port 4369). Tracks which nodes run on which ports locally. Nodes query remote EPMDs to find each other. Started automatically when first Erlang node starts.

**Hidden nodes:** Can inspect a cluster without being propagated to all nodes. Useful for nonintrusive monitoring.

### 8.2 Security (Magic Cookies)

Cookie stored in `~/.erlang.cookie`. All nodes in a cluster must share the same cookie. Set programmatically with `erlang:set_cookie(Node, Cookie)`. Protects against accidental cluster merges and basic connection attacks.

```erlang
auth:get_cookie().   % read current cookie
```

### 8.3 Connecting Nodes

```erlang
net_adm:ping('b@host')  % returns pong (connected) or pang (failed)
nodes()                  % list of currently connected nodes
node()                   % local node name
```

Nodes exchange their known-node lists on connection. A node killed is automatically removed from the cluster's node lists.

### 8.4 Remote Messaging

```erlang
Pid ! Message              % same syntax local or remote; pid encodes node
{RegName, Node} ! Message  % send to registered process on specific node
```

**Remote shells:** Press Ctrl-G, enter `r 'nodename'` to start a shell process on a remote node. Connect with `c`. Warning: `q()` shuts down the remote node; use Ctrl-G followed by `q` to exit safely.

### 8.5 Resource Discovery Algorithm

**State per node:**
- `target_resource_types`: "I want" — list of resource type atoms
- `local_resource_tuples`: "I have" — dict(type → [resources])
- `found_resource_tuples`: "I found" — dict(type → [resources])

**Trade resources protocol:**
1. Caller invokes `trade_resources()` — cast to local server
2. Local server broadcasts `{trade_resources, {node(), LocalResources}}` to all nodes (including self)
3. Each recipient checks if sender's resources match its want list; stores matching ones
4. Recipient replies with `{trade_resources, {noreply, itsOwnResources}}` — prevents infinite bounce

**Properties:**
- No single point of failure (peer-to-peer)
- No hardcoded topology
- Works with 1 node (good for testing)
- Stale entries must be cleaned manually (nodes that vanish leave their resources in tables)

---

## 9. Mnesia

### 9.1 Positioning

Mnesia is Erlang's built-in distributed, replicated, transactional, soft-real-time data store. It stores native Erlang terms without marshalling. Best for: session state, configuration, runtime data shared between nodes. Not designed for: hundreds of gigabytes of persistent data, replacing SQL databases.

### 9.2 Initialization Sequence

```erlang
erl -mnesia dir '"/path/to/dir"' -name nodename
mnesia:create_schema([node()])   % create schema on nodes
mnesia:start()                   % start Mnesia application
mnesia:info()                    % inspect running state
```

Schema must be created before Mnesia starts. Call `mnesia:delete_schema([node()])` to wipe and start fresh (destructive).

### 9.3 Table Types and Storage

**Table types:**

| Type | Key uniqueness | Implementation |
| --- | --- | --- |
| `set` (default) | Unique | Hash table |
| `ordered_set` | Unique | Ordered by key; iteration in order |
| `bag` | Non-unique (keys can repeat; distinct records) | Hash table |

**Storage types:**

| Type | Persistence | Speed |
| --- | --- | --- |
| `ram_copies` (default) | None (lost on restart) | Fastest |
| `disc_copies` | Disk + full RAM mirror | Fast reads; persists |
| `disc_only_copies` | Disk only | Slow (no `ordered_set`) |

A table can have different storage types on different nodes simultaneously. Storage type can be changed at runtime without stopping the system.

### 9.4 Table Creation

```erlang
mnesia:create_table(user,
    [{attributes, record_info(fields, user)},
     {type, set},
     {index, [field_name]},    % optional secondary indexes
     {disc_copies, [node()]}   % optional; default is ram_copies
    ]).
```

`record_info(fields, user)` resolves at compile time; cannot be called at runtime. First record field is always the primary key.

**Secondary indexes:** Speed up lookups on non-key fields. Cost: extra space and slower writes. Use `mnesia:index_read(Table, Value, FieldNameOrNumber)` to query by indexed field.

### 9.5 Transactions and Dirty Operations

**Transaction (ACID):**
```erlang
mnesia:transaction(fun() ->
    mnesia:read({user, Id}),
    mnesia:write(#user{id=Id, name="Bob"}),
    mnesia:delete({user, OldId})
end)
% Returns {atomic, Result} or {aborted, Reason}
```

**Dirty operations** (no transaction, no locking, ~10x faster):
```erlang
mnesia:dirty_read(Table, Key)
mnesia:dirty_write(Record)
mnesia:dirty_delete({Table, Key})
mnesia:dirty_index_read(Table, Value, FieldName)
```

Use dirty operations only when data inconsistency is acceptable (simple key-value caching, write-once data).

### 9.6 Querying

**Match specification:**
```erlang
mnesia:select(user, [{#user{id='$1', name=bob}, [], ['$1']}])
```

Format: `{Head, Conditions, Results}`. `'$1'`,`'$2'`... are capture variables. `'_'` matches anything. `'$_'` returns whole record. `'$$'` returns all bound variables.

**QLC (Query List Comprehensions):**
```erlang
-include_lib("stdlib/include/qlc.hrl").
mnesia:transaction(fun() ->
    Table = mnesia:table(user),
    qlc:eval(qlc:q([U#user.id || U <- Table, U#user.name =:= bob]))
end)
```

QLC is more readable and composable than match specifications.

### 9.7 Dynamic Replication Pattern

```erlang
init() ->
    mnesia:stop(),
    mnesia:delete_schema([node()]),
    mnesia:start(),
    {ok, CacheNodes} = resource_discovery:fetch_resources(simple_cache),
    dynamic_db_init(lists:delete(node(), CacheNodes)).

dynamic_db_init([]) ->
    % First node: create schema in RAM, create table
    mnesia:create_table(key_to_pid, [{index,[pid]},
                                     {attributes, record_info(fields, key_to_pid)}]);
dynamic_db_init([FirstNode|Rest]) ->
    % Subsequent node: connect to existing Mnesia cluster
    case mnesia:change_config(extra_db_nodes, [FirstNode]) of
        {ok, [_]} ->
            mnesia:add_table_copy(schema, node(), ram_copies),
            mnesia:add_table_copy(key_to_pid, node(), ram_copies),
            Tables = mnesia:system_info(tables),
            mnesia:wait_for_tables(Tables, 5000);
        _ ->
            dynamic_db_init(Rest)
    end.
```

**Caveat:** First node must start in isolation. If two nodes start simultaneously with no existing schema, both may believe the other is first, causing a race condition.

---

## 10. Packaging and Releases

### 10.1 Hierarchy

**Module** → **Application** → **Release** → **Target System**

- Module: encapsulates code
- Application: encapsulates dynamic behavior, lifecycle, metadata
- Release: set of versioned applications + ERTS + boot file + config
- Target System: installed release on a host machine

### 10.2 Release Metadata File (`.rel`)

```erlang
{release,
 {"ReleaseName", "ReleaseVersion"},
 {erts, "5.7.4"},
 [{kernel, "2.13.2"},
  {stdlib, "1.16.2"},
  {sasl, "2.1.5.3"},
  {myapp, "0.3.0"}
 ]}.
```

Must list all applications including transitive dependencies. Version strings must match installed versions exactly.

### 10.3 Boot and Script Files

```erlang
% Generate from .rel file:
systools:make_script("release_name", [local]).   % local = absolute paths (testing)
systools:make_script("release_name", []).         % for production packages

% Generate tarball:
systools:make_tar("release_name", [{erts, code:root_dir()}]).
```

`local` flag: uses absolute paths; suitable for testing only. Without `local`: paths relative to `$ROOT`; suitable for installation on any compatible host.

**Boot file:** Binary form of script; read by ERTS at startup.

**Script from modified boot file:** `systools:script2boot("release_name")` to regenerate `.boot` from modified `.script`.

### 10.4 System Configuration

`.config` file format:
```erlang
[{sasl, [{errlog_type, error}, {sasl_error_logger, {file, "sasl.log"}}]},
 {my_app, [{contact_nodes, [contact1@host, contact2@host]},
           {wait_for_nodes, 3000}]}
].
```

Reading config in code:
```erlang
application:get_env(AppName, Key)  % returns {ok, Value} or undefined
```

### 10.5 Starting a Target System

```
erl -sname mynode -boot ./releases/0.1.0/start -config ./releases/0.1.0/sys
erl -sname mynode -boot ./start -config ./sys -detached    % background daemon
erl ... -mode embedded                                      % no dynamic code loading
```

### 10.6 Release Package Structure

```
release.tar.gz
|-- erts-5.7.4/bin/         % runtime executables
|-- lib/
|   |-- kernel-2.13.2/ebin/
|   |-- myapp-0.3.0/ebin/
|   ...
|-- releases/
|   |-- 0.1.0/start.boot
|   |-- 0.1.0/sys.config
|   |-- myrelease.rel
|-- bin/                    % custom install/startup scripts (add manually)
```

**ERTS inclusion:** Makes package OS-specific. 32-bit ERTS won't run on 64-bit. Omit ERTS to require a separate compatible Erlang installation on target.

### 10.7 Contact Node Pattern for Cluster Bootstrap

```erlang
erl -name contact1 -setcookie xxx  % start two always-available blank nodes
erl -name contact2 -setcookie xxx

% In sc_app:start/2:
ok = ensure_contact(),   % fails if no contact node reachable
```

`ensure_contact/0` pings known contact nodes, waits for additional nodes to appear, proceeds when cluster is joined or timeout expires. All contact node names should be configurable via sys.config.

---

## 11. HTTP Interface and Custom Behaviours

### 11.1 HTTP Protocol Essentials

**Request format:**
```
METHOD /resource HTTP/1.1\r\n
Header: Value\r\n
...\r\n
\r\n
[body]
```

**Status code classes:** 2xx success, 3xx redirect, 4xx client error, 5xx server error.

**`Expect: 100-continue`:** Client requests permission before sending body. Server must reply `HTTP/1.1 100 Continue\r\n\r\n` to unblock client body transmission.

**RESTful cache mapping:**

| HTTP verb | URI | Cache operation | Response |
| --- | --- | --- | --- |
| `GET` | `/key` | `simple_cache:lookup(Key)` | `200 OK` + value or `404 Not Found` |
| `PUT` | `/key` | `simple_cache:insert(Key, Body)` | `200 OK` |
| `DELETE` | `/key` | `simple_cache:delete(Key)` | `200 OK` |

### 11.2 TCP Socket Options for HTTP

```erlang
gen_tcp:listen(Port, [binary,
                       {active, false},
                       {packet, http_bin},   % parse HTTP for you
                       {reuseaddr, true}])
```

`{packet, http_bin}`: socket parses HTTP line-by-line, sending structured messages:
- `{http, Socket, {http_request, Method, URI, Version}}`
- `{http, Socket, {http_header, _, Name, _, Value}}`
- `{http, Socket, http_eoh}` — end of headers

After switching to body mode: `inet:setopts(Socket, [{packet, raw}])`.

### 11.3 Defining a Custom Behaviour

```erlang
% In the behaviour module:
behaviour_info(callbacks) ->
    [{init,1}, {get,3}, {put,4}, {delete,3}, {post,4},
     {head,3}, {options,3}, {other_methods,4}];
behaviour_info(_) ->
    undefined.
```

Compiler calls `gen_web_server:behaviour_info(callbacks)` when processing `-behaviour(gen_web_server).` to verify all callbacks are exported.

---

## 12. Ports, Linked-in Drivers, and NIFs

### 12.1 Three Integration Mechanisms

| Mechanism | Safety | Speed | Communication | Reentrancy required |
| --- | --- | --- | --- | --- |
| Plain port | Crash-isolated | Moderate (byte stream over pipes) | stdin/stdout | No |
| Linked-in driver | VM crash on bug | Fast (direct C API calls) | `erl_driver` callbacks | Yes |
| NIF | VM crash on bug | Fastest (no overhead) | `erl_nif` API; function call | Yes |

**Default choice:** Plain port. Only upgrade to driver or NIF if profiling confirms a bottleneck.

**NIF constraint:** Runs in the scheduler thread; cannot be preempted. Long-running NIFs starve other Erlang processes. NIFs must complete quickly.

### 12.2 Plain Port API

**Open a port:**
```erlang
Port = open_port({spawn, "path/to/program"}, [binary, {packet, 4}, exit_status])
```

**Options:**
- `binary`: deliver data as binaries
- `{packet, N}`: N-byte (1/2/4) length-prefixed framing
- `exit_status`: receive `{Port, {exit_status, Code}}` when program exits
- `{env, [...]}`: set environment variables for the external program

**Send to port:**
```erlang
Port ! {self(), {command, Data}}
```

**Receive from port:**
```erlang
receive
    {Port, {data, Data}} -> ...;
    {Port, {exit_status, Code}} -> ...
end.
```

**Detecting failure:**
```erlang
handle_info({Port, {exit_status, Status}}, #state{port=Port}=State) ->
    error_logger:format("port exited: ~p", [Status]),
    NewPort = create_port(),
    {noreply, State#state{port=NewPort}}.
```

**C side (`{packet, 4}` framing):** Read 4-byte big-endian length header, then that many bytes. Write length header + data back to stdout.

**External term format:** `erlang:term_to_binary/1` and `binary_to_term/1` encode/decode Erlang terms. The `ei` C library provides `ei_decode_*` and `ei_x_encode_*` functions for C-side encoding/decoding. Version byte must be first byte of encoded term; use `ei_x_new_with_version()`.

### 12.3 Linked-in Driver (erl_driver API)

**Required changes from plain port:**
1. Replace `main()` with driver callbacks: `start`, `stop`, `output`
2. Fill in `ErlDrvEntry` structure with callback function pointers and `driver_name`
3. Use `DRIVER_INIT(name)` macro to register
4. Use `driver_alloc/driver_free` instead of `malloc/free`
5. Use `driver_output(port, buf, sz)` to send data back to Erlang
6. No `exit_status` option; no length-prefixed framing (`{packet,N}`)

**Opening a linked-in driver port:**
```erlang
erl_ddll:load(PrivDir, "driver_name"),
Port = open_port({spawn, "driver_name"}, [binary])
```

**Instance-specific data:** Allocate in `start` callback, return as `ErlDrvData`. Passed to all subsequent callbacks. Never use global variables.

**ErlDrvEntry key fields:**

| Field | Type | Notes |
| --- | --- | --- |
| `driver_name` | char* | Must match `DRIVER_INIT` name and `open_port` name |
| `start` | function | Called on `open_port`; allocate instance data here |
| `stop` | function | Called on port close; free instance data |
| `output` | function | Called when Erlang sends data to port |
| `control` | function | Like ioctl; called by `port_control/3` |
| `call` | function | Like `control` but uses external term format |

### 12.4 NIF (erl_nif API)

**Erlang stub:**
```erlang
-on_load(init/0).

init() ->
    erlang:load_nif(filename:join([code:priv_dir(?APPNAME), "nif_name"]), 0).

parse_document(Data) ->
    erlang:nif_error(nif_not_loaded).  % overridden when NIF loads
```

**`-on_load`:** Causes `init/0` to be called automatically when module loads; no explicit startup required.

**`erlang:nif_error/1`:** Throws exception if NIF not loaded; also signals to Dialyzer that actual behavior is elsewhere.

**C NIF structure:**
```c
#include <erl_nif.h>

static ERL_NIF_TERM my_func(ErlNifEnv *env, int argc, const ERL_NIF_TERM argv[]) {
    // validate and process
    return enif_make_tuple2(env,
        enif_make_atom(env, "ok"),
        enif_make_binary(env, &result_binary));
}

static ErlNifFunc nif_funcs[] = {
    {"my_func", 1, my_func}
};

ERL_NIF_INIT(module_name, nif_funcs, load_cb, reload_cb, upgrade_cb, unload_cb)
```

**JSON → Erlang representation:**

| JSON | Erlang |
| --- | --- |
| `null` | `'undefined'` |
| `true` / `false` | `'true'` / `'false'` |
| Numbers | `integer()` or `float()` |
| Strings | `binary()` |
| Arrays `[a,b]` | Tuples `{a,b}` |
| Objects `{"k":v}` | Lists of pairs `[{<<k>>,v}]` |

---

## 13. Java Integration via Jinterface

### 13.1 Jinterface Concepts

A Java program can join an Erlang cluster by masquerading as a node. Jinterface provides Java classes that map to Erlang distribution concepts.

**Key classes:**

| Java class | Erlang concept |
| --- | --- |
| `OtpNode` | Erlang node |
| `OtpMbox` | Registered process / mailbox |
| `OtpErlangTuple` | Tuple |
| `OtpErlangAtom` | Atom |
| `OtpErlangBinary` | Binary |
| `OtpErlangString` | String (list of chars) |
| `OtpErlangPid` | Pid |
| `OtpErlangRef` | Reference |
| `OtpErlangInt`/`Long`/etc. | Integer |

**Node creation:**
```java
OtpNode node = new OtpNode("javaNode", "cookie");
OtpMbox mbox = node.createMbox("registeredName");
```

**EPMD requirement:** EPMD must already be running before starting a Jinterface node. Ensure an Erlang node starts first (even if temporary), which starts EPMD as a side effect.

**Sending from Java to Erlang:**
```java
OtpErlangObject msg = new OtpErlangTuple(new OtpErlangObject[]{atom, str, integer});
mbox.send(erlangPid, msg);   // by pid
mbox.send("regname", "erlangNode@host", msg);  // by registered name
```

**Receiving in Java:**
```java
OtpErlangObject msg = mbox.receive();   // blocks
OtpErlangTuple t = (OtpErlangTuple) msg;
String atom = ((OtpErlangAtom) t.elementAt(0)).atomValue();
```

### 13.2 Erlang → Java Protocol Pattern

Use `make_ref()` for correlation:
```erlang
put(JavaNode, Key, Value) ->
    Ref = make_ref(),
    {hbase_server, JavaNode} ! {put, self(), Ref, term_to_binary(Key), term_to_binary(Value)},
    receive
        {reply, Ref, ok} -> ok
    after 3000 -> {error, timeout}
    end.
```

Convert Erlang terms to binaries before sending (`term_to_binary/1`); Java receives opaque byte arrays and can pass them to storage without understanding the data. Reverse with `binary_to_term/1` on retrieval.

### 13.3 HBase Bridge Architecture

```
Simple Cache (Erlang)
    |
    sc_hbase.erl  -- protocol: {get/put/delete, From, Ref, Key, [Value]}
    |
    (Erlang distribution)
    |
HBaseNode.java (OtpNode)
    |-- single OtpMbox "hbase_server"
    |-- ExecutorService thread pool
    |-- HBaseTask.java (Runnable, handles per-request)
    |-- HBaseConnector.java (wraps HBase Java API)
    |
HBase database
```

**Pattern:** Java thread pool handles requests asynchronously. Single mailbox is an intake bottleneck; acceptable for moderate load. For high throughput, create multiple mailboxes.

---

## 14. Optimization and Performance

### 14.1 Methodology (SMART Goals)

1. **Define goals**: Specific, Measurable, Attainable, Realistic, Timely
2. **Establish baseline**: measure before any changes
3. **Profile**: find actual bottlenecks (don't guess)
4. **Decide**: attack one problem at a time; pick best ROI
5. **Measure again**: confirm improvement; compare to baseline
6. Repeat until goals met

### 14.2 cprof (Call Count Profiling)

- Counts function calls; ~10% overhead
- Suitable for production use
- No special recompilation needed

```erlang
cprof:start(),
% ... run code ...
cprof:pause(),
cprof:analyse(module_name).
% Returns [{module, total_calls, [{func/arity, count}, ...]}]
```

BIFs (`erlang:integer_to_list`, etc.) cannot be counted by `cprof`.

### 14.3 fprof (Execution Time Profiling)

- Wall-clock and own-time per function; ~10x overhead
- Not suitable for production; use in development/staging
- Requires `runtime_tools` application

```erlang
fprof:trace(start),
% ... run code ...
fprof:trace(stop),
fprof:profile(),
fprof:analyse([{dest, "profile.txt"}]).
```

**Reading profile.txt:**
- `CNT`: call count
- `ACC`: accumulated time (function + callees), ms
- `OWN`: time spent within function only, ms
- Lines above `%` marker: callers of this function
- Lines below `%` marker: functions called by this function
- `suspend`: time waiting for messages or preempted
- `garbage_collect`: GC time (included in own time)

**Investigation order:** Check suspend and GC times first; then look for functions with high OWN time.

### 14.4 Data Type Performance

**Integer arithmetic:** Small integers (≤28-bit signed on 32-bit) are immediate values (1 word). Larger integers become bignums (3+ words); arithmetic slows. Restructure loops to avoid bignum ranges when possible.

**Atom efficiency:** Comparison is O(1) (integer compare). Use atoms as labels and tags freely. Never create atoms dynamically from user input (`list_to_atom/1` is permanent; use `list_to_existing_atom/1` to guard against exhausting the table).

**Binary efficiency:**
- Small binaries (≤64 bytes): heap-allocated, copied on send
- Large binaries (>64 bytes): reference-counted in shared area; only pointer copied between local processes
- Use `bin_opt_info` compiler flag to check binary pattern optimization

**String vs. binary:** A string (list of chars) uses 2 words/char; a binary uses ~1 byte/char. For stored/persistent text, prefer binaries.

**Tuple updates:** Creating a new tuple with one field changed copies all N+1 words. For frequently-updated state, consider nesting (tree of tuples) to reduce copy cost, at the expense of access speed.

**List construction:** Always build left (prepend), reverse at end. Right-append (`++`) copies the left list every call.

### 14.5 Process Performance

**OTP behavior overhead:** `gen_server:start_link` is synchronous (waits for `init/1`). For high-throughput transient processes, raw `spawn` with minimal logic may outperform an OTP behavior. Use only after profiling confirms OTP overhead is the bottleneck.

**Initial heap size:** Default 233 words. For short-lived processes with predictable memory needs:
```erlang
erlang:spawn_opt(Fun, [{min_heap_size, Words}])
```
Pre-allocating avoids GC and heap resizing for the process lifetime. Tradeoff: wastes memory if overestimated.

**Hibernation:** For long-lived processes that sleep most of the time:
```erlang
proc_lib:hibernate(Mod, Func, Args)
```
Discards call stack, forces GC (minimizes heap), sleeps until message arrives. Use `proc_lib:hibernate/3` not `erlang:hibernate/3` within OTP behaviors.

### 14.6 Function and Clause Performance

**Pattern matching compilation:** Compiler groups and reorders mutually exclusive clauses for efficiency. Clauses that could match the same inputs are kept in order. Avoid introducing variables in the middle of otherwise-atom-matchable clause sets, as they prevent grouping.

**Tail vs. body recursion:** Modern BEAM makes the difference smaller than historically. Measure both if critical; the elegant form often wins.

**Clause ordering for guards:** When guard tests can overlap (e.g., range checks), order matters and compiler cannot reorder. Write the most specific clauses first.

### 14.7 Common Pitfalls Summary

| Pitfall | Problem | Fix |
| --- | --- | --- |
| `++ ` in loop | O(N²) copy | Prepend then `lists:reverse/1` |
| `--` on long lists | O(N×M) | Sort + `ordsets:subtract/2` |
| `length/1` in guard | O(N) per call | Pattern match `[]` vs `[_|_]` |
| `list_to_atom/1` dynamically | Atom table leak | Use `list_to_existing_atom/1` |
| `apply/3` when arity known | 6-10x overhead | Use `Mod:Func(Args...)` directly |
| `size/1` ambiguity | Works on tuples and binaries; confusing | Use `tuple_size/1`, `byte_size/1`, `bit_size/1` |
| Global variables in linked-in driver | Non-reentrant | Use instance-specific data via `ErlDrvData` |
| Long-running NIF | Starves scheduler | Only use for fast operations |
| `gen_server:call` between two servers | Deadlock risk | Use `gen_server:cast` for inter-server |
| Storing strings in ETS/Mnesia | Memory bloat | Convert to binaries first |

---

## 15. Communication Strategy Selection

### 15.1 Asynchronous vs. Synchronous Distribution

**Asynchronous cache replication:**
- Sender returns immediately; other nodes update asynchronously
- Weak consistency: brief window of inconsistency
- Implementation: broadcast `cast` to all known nodes
- Use when: eventual consistency acceptable; latency paramount

**Synchronous cache replication:**
- Sender blocks until all nodes confirm update
- Strong consistency: caller knows all nodes updated before returning
- Naive implementation: sequential calls to N nodes → N × round_trip latency
- Better: parallel calls (fan-out) then collect responses
- Alternative: use a distributed database (Mnesia) with `disc_copies` and `wait_for_tables`

**Decision principle:** Default to asynchronous; use synchronous only when the application cannot tolerate the inconsistency window.

### 15.2 Synchronous Communication Timeout

Any synchronous call must have a timeout (`gen_server:call/3` third argument, `after` clause in `receive`). Without timeouts, a dead remote node causes the caller to block forever.

---

## 16. EDoc

**Module-level tags (in first comment block):**
```erlang
%% @author Name <email>
%% @copyright Year Author
%% @doc Module description.
%% @end
```

**Function-level tags:**
```erlang
%% @spec function(Type) -> ReturnType
%% @doc Function description.
%% @end
```

**Generating documentation:**
```erlang
edoc:application(AppName).              % for full application
edoc:application(AppName, ".", Options). % with options
```

Output: HTML in `doc/` directory.

---

## 17. Referential Transparency and Lists

**Referential transparency:** A bound name always refers to the same value, regardless of what code runs with it. Enables safe concurrent programming without locks: no covert mutation channels between processes.

**Implication for lists:** Cannot add to the right end of an existing list without disturbing all references to it. Therefore: prepend to left (creates new cell pointing to unchanged original list); reverse at end. This is both correct and efficient.

**List cell memory:** 2 words per cell (no header word needed, unlike tuples). Prepending is O(1). Appending is O(N) (must copy entire left list to add tail pointer).

---

## 18. Key Design Principles

1. **Let it crash.** Write code for the success path; supervision handles failure recovery.
2. **Separation of generic and specific.** OTP behaviours separate container (reusable infrastructure) from callback (application logic).
3. **Encapsulate storage.** Wrap all database operations in a module (`sc_store`) so the storage implementation can change without touching the rest of the codebase.
4. **Keep supervisors free of application logic.** Supervisors must be highly reliable; bugs in supervisor code compromise the entire fault tolerance hierarchy.
5. **Configuration at the top.** Read `application:get_env/2` in `start/2` functions, not deep in logic. Pass configuration as function arguments. Maximizes referential transparency.
6. **Measure, then optimize.** Profile before changing code for performance. Verify improvements with measurements. Do not sacrifice correctness or clarity for speculative speed gains.
7. **Asynchronous by default.** Use `gen_server:cast` for inter-server communication. Use `gen_server:call` only when a synchronous reply is required.
8. **Protocol as tagged 2-tuples.** Message protocol messages as `{Tag, Data}` consistently; avoid mixing tuple arities in the same protocol.
9. **Prefer plain ports.** Use linked-in drivers or NIFs only when profiling proves ports are the bottleneck.
10. **External term format for C integration.** Use `term_to_binary/binary_to_term` on the Erlang side and the `ei` library on the C side for type-safe, structured data exchange across port boundaries.
