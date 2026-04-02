# Designing for Scalability with Erlang/OTP — Practitioner Reference

*Extracted from: Designing for Scalability with Erlang/OTP by Francesco Cesarini and Steve Vinoski (O'Reilly)*

---

## How to Use This Document

This is an operator's manual, not a summary. Every section contains the exact mechanisms, decision rules, API signatures, file formats, and architectural patterns from the source. Cross-reference by the chapter headings. When you need to know what a callback returns, what a file format looks like, or which architectural tradeoff applies to your situation, use this document directly.

---

## Part 1: The Erlang Language Primitives

### Pattern Matching and Single Assignment

- Variables are single-assignment. A variable bound once cannot be rebound in the same scope.
- Pattern matching occurs on function clauses, `case`, `receive`, and assignment.
- The `=` operator is a match operator, not assignment. `{ok, X} = some_call()` both matches the tuple shape and binds `X`.
- Unmatched function clauses cause a `function_clause` exception; unmatched `case` raises `case_clause`.

### Tail Recursion

- A function is tail-recursive only when the recursive call is the last operation — no pending work after the call.
- Non-tail recursion grows the call stack linearly. Tail recursion runs in constant stack space via the BEAM's loop optimization.
- Use an accumulator parameter to convert non-tail recursion to tail recursion: `sum([], Acc) -> Acc; sum([H|T], Acc) -> sum(T, H+Acc)`.

### Anonymous Functions (Funs)

- Syntax: `F = fun(X) -> X * 2 end`.
- Closures capture variables from the enclosing scope at creation time.
- Higher-order functions: `lists:map/2`, `lists:filter/2`, `lists:foldl/3`, `lists:foldr/3`.

### Processes

- Spawn: `Pid = spawn(Module, Function, Args)` or `Pid = spawn(fun() -> ... end)`.
- Process identifier (Pid) is opaque; can be sent across nodes.
- No shared memory between processes — all communication via message passing.

### Message Passing

- Send: `Pid ! Message` — asynchronous, non-blocking, fire-and-forget.
- Receive:
  ```erlang
  receive
      Pattern1 -> Action1;
      Pattern2 -> Action2
  after Timeout ->
      TimeoutAction
  end
  ```
- Selective receive: patterns matched in order; unmatched messages remain in the mailbox.
- All messages in mailbox are scanned on each receive — large mailboxes degrade performance.

### Links

- Bidirectional: if either linked process dies, the other receives an `EXIT` signal.
- `link(Pid)` — establish link.
- `spawn_link(M, F, A)` — atomic spawn + link.
- Default: `EXIT` signal kills the receiving process unless it is trapping exits.
- Trap exits: `process_flag(trap_exit, true)` — converts `EXIT` signals into `{'EXIT', Pid, Reason}` messages.
- Normal exit (`Reason = normal`) does NOT kill linked processes.

### Monitors

- Unidirectional: the monitoring process receives a `DOWN` message; the monitored process is unaffected.
- `Ref = monitor(process, Pid)` — establish monitor; returns a unique reference.
- `DOWN` message: `{'DOWN', Ref, process, Pid, Reason}`.
- `demonitor(Ref)` — cancel monitor.
- `demonitor(Ref, [flush])` — cancel and flush any pending `DOWN` from mailbox.
- Use monitors for client-server patterns where the server should detect client death.

### Records

- Compile-time syntactic sugar over tuples.
- Definition: `-record(Name, {Field1, Field2 = Default, ...})`.
- Usage: `#Name{Field1 = Val}`, `Record#Name.Field`, `Record#Name{Field = NewVal}`.
- Records are stored as tuples at runtime; `is_record/2` checks.

### Maps

- Key-value store; keys can be any Erlang term.
- Create: `#{key => value}`.
- Update existing key: `Map#{key := NewValue}` — fails if key absent.
- Insert or update: `Map#{key => Value}`.
- Pattern match: `#{key := Var} = Map`.
- `maps:get/2`, `maps:put/3`, `maps:update/3`, `maps:remove/2`, `maps:to_list/1`, `maps:from_list/1`.

### ETS (Erlang Term Storage)

- In-process memory tables; no garbage collection overhead per entry.
- Table types: `set`, `ordered_set`, `bag`, `duplicate_bag`.
- Access: `public` (any process), `protected` (owner writes, all read), `private` (owner only).
- Key operations: `ets:new/2`, `ets:insert/2`, `ets:lookup/2`, `ets:delete/2`, `ets:match/2`, `ets:select/2`, `ets:update_counter/3` (atomic increment/decrement).
- ETS tables are owned by the creating process; they are deleted when the owner dies.
- Workaround: create ETS table in a supervisor so the table outlives individual workers.

### Code Upgrades (Language Level)

- BEAM supports two versions simultaneously: current and old.
- `?MODULE:Function(Args)` — fully qualified call; always dispatches to current code.
- Unqualified calls use whichever version the process is running.
- `code:purge(Module)` — removes old version; kills processes still running old code.
- `code:soft_purge(Module)` — purges old code only if no processes are using it.
- `-vsn(Version)` attribute declares the module version; omit to use the md5 digest.
- `beam_lib:md5(BeamFile)` — retrieve the md5 of a compiled module.
- Two-version limit: loading a third version purges the old code, killing processes on it.

### Distributed Erlang

- Node naming: `-name fully.qualified@host` (long names) or `-sname shortname` (short names).
- Security: nodes with matching cookies can connect. `-setcookie Cookie` or `~/.erlang.cookie`.
- Connect: `net_adm:ping(Node)` returns `pong` on success.
- Topology: fully meshed by default — every node connects to every other node.
- Practical limit: ~70–100 nodes before single-process bottlenecks (rex, net_kernel) and connection overhead (5050 TCP connections at 100 nodes) become limiting.
- Hidden nodes: `-hidden` flag; not part of the mesh; connect via explicit `net_adm:ping`.
- `nodes()` — list of connected non-hidden nodes.
- `-connect_all false` — disable automatic full-mesh connections.

### Multicore and Schedulers

- One scheduler thread per CPU core by default.
- Schedulers run Erlang processes using a preemptive reduction-based system.
- Each process gets a reduction budget (~2000 reductions per scheduling slot).
- Reduction = roughly one function call.
- Process suspended when: reduction count exhausted, or `receive` has no matching messages.
- BEAM penalizes senders to overloaded processes by increasing send reduction cost.
- `erl +S N` — run with N schedulers (useful for stress testing on fewer cores).

---

## Part 2: OTP Behaviors

### Behavior Architecture

- Every OTP behavior = generic module (provided by OTP) + callback module (your code).
- Generic module handles infrastructure: receive loops, timeouts, error handling, code upgrades, sys integration.
- Callback module provides business logic via a defined set of functions.
- `-behavior(gen_server).` or `-behaviour(gen_server).` — both spellings accepted.
- Race condition in naive call implementation: use a monitor reference as a unique message tag to prevent cross-contamination between concurrent calls.

### gen_server

**Starting:**
```erlang
gen_server:start_link({local, Name}, Module, Args, Options)
gen_server:start_link({global, Name}, Module, Args, Options)
gen_server:start_link({via, RegMod, Name}, Module, Args, Options)
gen_server:start_link(Module, Args, Options)
```
- Options: `[{timeout, Timeout}, {debug, DbgOpts}, {spawn_opt, SpawnOpts}]`
- Default start timeout: 5000ms.

**Callback signatures:**
```erlang
Module:init(Args) ->
    {ok, State} | {ok, State, Timeout} | {ok, State, hibernate} |
    {stop, Reason} | ignore

Module:handle_call(Request, From, State) ->
    {reply, Reply, NewState} | {reply, Reply, NewState, Timeout} |
    {reply, Reply, NewState, hibernate} |
    {noreply, NewState} | {noreply, NewState, Timeout} |
    {noreply, NewState, hibernate} |
    {stop, Reason, Reply, NewState} | {stop, Reason, NewState}

Module:handle_cast(Msg, State) ->
    {noreply, NewState} | {noreply, NewState, Timeout} |
    {noreply, NewState, hibernate} | {stop, Reason, NewState}

Module:handle_info(Msg, State) ->
    same returns as handle_cast

Module:terminate(Reason, State) -> term()

Module:code_change(OldVsn, State, Extra) ->
    {ok, NewState} | {error, Reason}
```

**Client API:**
- `gen_server:call(Server, Request)` — synchronous; default 5000ms timeout.
- `gen_server:call(Server, Request, Timeout)` — `Timeout` in ms or `infinity`.
- `gen_server:cast(Server, Msg)` — asynchronous.
- `gen_server:reply(From, Reply)` — deferred reply from another process.
- `gen_server:multi_call(Nodes, Name, Request)` — synchronous call to all named servers across nodes.
- `gen_server:abcast(Nodes, Name, Msg)` — async cast to all named servers across nodes.

**Timeout behavior:** If `Timeout` ms pass with no messages, `handle_info(timeout, State)` is called. Never use the default 5000ms blindly; always set explicitly.

**Hibernate:** `{noreply, State, hibernate}` suspends the process and GCs its heap; useful for processes with large state that sit idle.

### gen_fsm

**State function dispatch:**
- Asynchronous event to specific state: `gen_fsm:send_event(Fsm, Event)` → `Module:StateName(Event, LoopData)`
- Synchronous event to specific state: `gen_fsm:sync_send_event(Fsm, Event)` → `Module:StateName(Event, From, LoopData)`
- Asynchronous event to all states: `gen_fsm:send_all_state_event(Fsm, Event)` → `Module:handle_event(Event, StateName, LoopData)`
- Synchronous event to all states: `gen_fsm:sync_send_all_state_event(Fsm, Event)` → `Module:handle_sync_event(Event, From, StateName, LoopData)`

**State function return values:**
```erlang
Module:StateName(Event, LoopData) ->
    {next_state, NextState, NewLoopData} |
    {next_state, NextState, NewLoopData, Timeout} |
    {next_state, NextState, NewLoopData, hibernate} |
    {stop, Reason, NewLoopData}

Module:StateName(Event, From, LoopData) ->
    {reply, Reply, NextState, NewLoopData} |
    {reply, Reply, NextState, NewLoopData, Timeout} |
    {next_state, NextState, NewLoopData} | ... | {stop, Reason, Reply, NewLoopData}
```

**Other callbacks:**
```erlang
Module:handle_info(Msg, StateName, LoopData) -> {next_state, ...} | {stop, ...}
Module:terminate(Reason, StateName, LoopData) -> term()
Module:code_change(Vsn, StateName, LoopData, Extra) ->
    {ok, NewStateName, NewLoopData} | {error, Reason}
```

**State timeout:** `{next_state, StateName, LoopData, Timeout}` — if `Timeout` ms elapse with no event, `Module:StateName(timeout, LoopData)` is called. Reset by any event.

**FIFO guarantee:** Events are processed in the order received. No priority mechanisms.

### gen_event

**Event manager:**
- `gen_event:start_link({local, Name})` — start named event manager.
- `gen_event:add_handler(Mgr, Handler, Args)` — add handler module.
- `gen_event:add_sup_handler(Mgr, Handler, Args)` — add supervised handler; manager sends `{gen_event_EXIT, Handler, Reason}` to caller if handler crashes.
- `gen_event:swap_handler(Mgr, {OldHandler, Args1}, {NewHandler, Args2})` — atomic swap.
- `gen_event:delete_handler(Mgr, Handler, Args)` — remove handler.
- `gen_event:notify(Mgr, Event)` — async event to all handlers.
- `gen_event:sync_notify(Mgr, Event)` — synchronous; blocks until all handlers process.
- `gen_event:call(Mgr, Handler, Request)` — synchronous call to a single handler.

**Handler callbacks:**
```erlang
Module:init(Args) -> {ok, State} | {error, Reason}
Module:handle_event(Event, State) -> {ok, NewState} | remove_handler | {swap_handler, Args1, NewHandler, Args2}
Module:handle_call(Request, State) -> {ok, Reply, NewState} | ...
Module:handle_info(Info, State) -> {ok, NewState} | remove_handler | ...
Module:terminate(Reason, State) -> term()
Module:code_change(OldVsn, State, Extra) -> {ok, NewState}
```

**SASL alarm handler:** `alarm_handler:set_alarm({AlarmId, AlarmDesc})` and `alarm_handler:clear_alarm(AlarmId)`. Default handler logs to SASL. Replace with `gen_event:swap_handler(alarm_handler, {alarm_handler, swap}, {MyHandler, Args})`.

### Supervisors

**Starting:**
```erlang
supervisor:start_link({local, Name}, Module, Args)
```

**init/1 return:**
```erlang
Module:init(Args) ->
    {ok, {SupervisorSpec, [ChildSpec]}} | ignore
```

**SupervisorSpec:**
```erlang
{RestartStrategy, MaxRestarts, MaxSeconds}
```

**Restart strategies:**
- `one_for_one` — restart only the crashed child.
- `one_for_all` — restart all children when any one crashes.
- `rest_for_one` — restart the crashed child and all children started after it.
- `simple_one_for_one` — all children have the same spec; add/remove dynamically.

**MaxRestarts / MaxSeconds:** If more than `MaxRestarts` restarts occur in `MaxSeconds`, the supervisor itself terminates.

**ChildSpec format:**
```erlang
{ChildId, {Module, Function, Args}, Restart, Shutdown, Type, Modules}
```
- `ChildId` — term used internally to identify the child.
- `{Module, Function, Args}` — MFA to call to start the child.
- `Restart`: `permanent` (always restart), `transient` (restart on abnormal exit only), `temporary` (never restart).
- `Shutdown`: integer milliseconds (graceful timeout), `brutal_kill` (immediate SIGKILL), `infinity` (wait forever — for supervisors).
- `Type`: `worker` or `supervisor`.
- `Modules`: `[Module]` for static modules, `dynamic` for dynamically loaded modules.

**Dynamic children (simple_one_for_one):**
- `supervisor:start_child(Sup, ExtraArgs)` — start a new child.
- `supervisor:terminate_child(Sup, Pid)` — terminate a specific child.
- `supervisor:delete_child(Sup, Id)` — remove child spec.
- `supervisor:count_children(Sup)` — counts by type.
- `supervisor:which_children(Sup)` — list all children.

**supervisor_bridge:** Wraps non-OTP processes in a supervisor-compatible interface.

**ETS in supervisor trick:** Create ETS tables in the supervisor `init/1` instead of in the worker. The supervisor outlives the worker, so the table persists through worker restarts.

**Async init trick:** Return `{ok, State, 0}` from `init/1` to immediately trigger a `handle_info(timeout, ...)` call, deferring slow initialization work out of the synchronous start path.

---

## Part 3: Applications

### Application Types

- **Normal application:** Has a top-level supervisor process tree. Most applications are normal.
- **Library application:** No processes; just modules and configuration. No `mod` entry in `.app` file.

### Application Structure

Directory layout:
```
AppName-Vsn/
    ebin/       .beam files + AppName.app
    src/        .erl source files
    priv/       private data, port drivers, shared libraries
    include/    .hrl header files
```

### Application Resource File (.app)

```erlang
{application, AppName,
    [{description, "Text description"},
     {vsn, "1.0"},
     {modules, [Mod1, Mod2, ...]},
     {registered, [Name1, Name2, ...]},
     {applications, [kernel, stdlib, ...]},
     {env, [{Key, Value}, ...]},
     {mod, {CallbackModule, StartArgs}},
     {id, "AppId"},
     {included_applications, [App1, ...]},
     {start_phases, [{Phase, Args}, ...]}
    ]}.
```

- `modules` — all modules in the application (used by release handler for upgrades).
- `registered` — all registered process names (used by systools to detect clashes).
- `applications` — list of applications that must be started before this one.
- `mod` — required for normal applications; omit for library applications.
- `included_applications` — applications started by this application's supervisor tree, not the application controller.

### Application Lifecycle

**Startup sequence:**
1. `application:ensure_all_started(App)` — starts all dependencies, then the application.
2. Application controller starts an application master for the application.
3. Application master calls `Module:start(Type, StartArgs)`.
4. `Module:start/2` must start the top-level supervisor.

**Callbacks:**
```erlang
Module:start(StartType, StartArgs) ->
    {ok, Pid} | {ok, Pid, State} | {error, Reason}
    %% StartType: normal | {takeover, Node} | {failover, Node}

Module:stop(State) -> ok

Module:prep_stop(State) -> NewState  %% called before stop/1

Module:start_phase(Phase, StartType, PhaseArgs) -> ok | {error, Reason}

Module:config_change(Updated, New, Deleted) -> ok
```

**Termination strategies (from the application's perspective):**
- `temporary` — application termination has no effect on other applications or the VM.
- `transient` — abnormal termination shuts down all applications and the VM.
- `permanent` — any termination (normal or abnormal) shuts down all applications and the VM.

**Environment variables:**
- `application:get_env(Key)` → `{ok, Value} | undefined`
- `application:get_env(App, Key)` → `{ok, Value} | undefined`
- `application:get_all_env()` → `[{Key, Value}]`
- `application:set_env(App, Key, Value)` — runtime override.

**Config file** (`.config` suffix):
```erlang
[{Application, [{Key, Value}, ...]}, ...]
```
- `erl -config FileName` — load config file (omit `.config` extension).
- `erl -Application Key Value` — override individual env variable from command line.

### Distributed Applications

Configure in `sys.config` under `kernel`:
```erlang
[{kernel,
    [{distributed, [{AppName, Timeout, [Node1, {Node2, Node3}, Node4]}]},
     {sync_nodes_mandatory, [Node1]},
     {sync_nodes_optional, [Node2, Node3]},
     {sync_nodes_timeout, 15000}]}].
```

- `distributed` list: nodes listed first have higher priority; `{Node2, Node3}` means equal priority.
- `Timeout` — milliseconds to wait for another node to take over before starting locally.
- Application controller will failover to the next node if the current node goes down.
- `StartType` in `start/2` will be `{takeover, Node}` or `{failover, Node}` accordingly.

### SASL Application

SASL (System Architecture Support Libraries) provides:
- Supervisor reports (abnormal child termination)
- Progress reports (child start / restart)
- Error reports (behavior termination)
- Crash reports (proc_lib-started processes)

SASL env vars:
- `sasl_error_logger`: `tty` | `{file, FileName}` | `false`
- `errlog_type`: `error` | `progress` | `all`
- `utc_log`: `true` | `false`

Binary log handler (rolling files):
- `error_logger_mf_h` — add via `error_logger:add_report_handler/2`.
- `error_logger_mf_dir` — directory for log files.
- `error_logger_mf_maxbytes` — max bytes per file.
- `error_logger_mf_maxfiles` — max number of files before wraparound.

Report browser: `rb:start/0`, `rb:list/0`, `rb:show(N)`, `rb:help/0`.

### Combining Application and Supervisor Callbacks

Common pattern — single module implements both behaviors:
```erlang
-module(my_app).
-behavior(application).
-behavior(supervisor).

start(_Type, _Args) ->
    supervisor:start_link({local, ?MODULE}, ?MODULE, []).

stop(_Data) -> ok.

init(_Args) ->
    {ok, {{rest_for_one, 2, 3600}, [
        {child1, {child1, start_link, []}, permanent, 2000, worker, [child1]}
    ]}}.
```

---

## Part 4: Special Processes

### Requirements for OTP-Compliant Processes

A process is OTP-compliant if it:
1. Is started with `proc_lib`.
2. Links to its parent.
3. Handles system messages (`{system, From, Msg}`).
4. Returns its module list if using dynamic code loading.

### Starting with proc_lib

**Synchronous start (preferred for supervisors):**
```erlang
proc_lib:start_link(Module, init, [self(), ...Args])
```
In the `init` function, call `proc_lib:init_ack({ok, self()})` after setup is complete. The `start_link` call blocks until `init_ack` is called.

**Async variants:** `proc_lib:spawn/3`, `proc_lib:spawn_link/3`, `proc_lib:spawn_opt/4`.

### Debug Support

Initialize debug options:
```erlang
Debug = sys:debug_options(DbgOpts)
%% DbgOpts examples: [trace], [log], [{log, N}], [statistics]
```

Generate debug events in the receive loop:
```erlang
NewDebug = sys:handle_debug(Debug, fun debug/3, Extra, Event)
```
`fun debug/3` is your formatter: `fun(Dev, Event, Extra) -> io:format(Dev, "~p~n", [Event]) end`.

### Handling System Messages

In the receive loop, always handle:
```erlang
{system, From, Msg} ->
    sys:handle_system_msg(Msg, From, Parent, ?MODULE, Debug, LoopData)
```
This call must be tail-recursive — `handle_system_msg` will call `system_continue/3` to resume.

Required module-level callbacks:
```erlang
Module:system_continue(Parent, Debug, LoopData) -> receive_loop(...)
Module:system_terminate(Reason, Parent, Debug, LoopData) -> cleanup, exit(Reason)
```

### Handling Parent EXIT

```erlang
{'EXIT', Parent, Reason} ->
    cleanup(...),
    exit(Reason)
```
Do not forget this; if the parent dies, a properly linked child must also die.

### Dynamic Module Callback

```erlang
{get_modules, From} ->
    From ! {modules, [?MODULE]}
```
Required if the process uses code that may be hot-upgraded.

### Special Process Code Change

```erlang
Module:system_code_change(LoopData, Module, Vsn, Extra) ->
    {ok, NewLoopData}
```

### Hibernate in Special Processes

```erlang
proc_lib:hibernate(Module, Function, Args)
```
Preserves all debug and logging state across the hibernate/wake cycle.

### Custom Behaviors

Define `-callback` directives (preferred over `behavior_info/1`):
```erlang
-module(my_behavior).
-callback init(Args :: term()) -> {ok, State :: term()}.
-callback handle_msg(Msg :: term(), State :: term()) ->
    {ok, NewState :: term()} | {stop, Reason :: term()}.
```

Rules:
- The generic module name is the behavior name.
- List all mandatory callbacks.
- Callback modules use `-behavior(my_behavior).`
- Compile the generic module before the callback module.

---

## Part 5: The sys Module

### Tracing and Logging

- `sys:trace(Pid, true)` — enable trace output to terminal.
- `sys:trace(Pid, false)` — disable trace.
- `sys:log(Pid, true)` — enable in-memory logging of last N events (default 10).
- `sys:log(Pid, {true, N})` — log last N events.
- `sys:log(Pid, false)` — disable.
- `sys:log(Pid, get)` — retrieve logged events.
- `sys:log_to_file(Pid, FileName)` — redirect log to file.
- `sys:install(Pid, {Fun, FunState})` — install custom debug handler.

### Statistics and Status

- `sys:statistics(Pid, true)` — start collecting stats.
- `sys:statistics(Pid, false)` — stop collecting.
- `sys:statistics(Pid, get)` — retrieve stats: `{ok, [{start_time,...},{current_time,...},{reductions,...},{messages_in,...},{messages_out,...}]}`.
- `sys:get_status(Pid)` — full process status including module-specific info.
- `sys:get_state(Pid)` — retrieve current state.
- `sys:replace_state(Pid, Fun)` — modify state in place: `Fun(State) -> NewState`.

### Control

- `sys:suspend(Pid)` — stop processing of user messages; system messages still handled.
- `sys:resume(Pid)` — resume normal processing.

### BEAM Garbage Collection

- Per-process heaps — no stop-the-world GC.
- Generational semispace copying collector (Cheney algorithm).
- Fibonacci-sequence heap growth strategy.
- Minor GC: promotes survivors to older generation.
- Major (full) GC: triggered when heap reaches fullsize limit.
- Binaries >64 bytes stored on shared binary heap (reference-counted); process heap holds a pointer.
- Binary heap GC triggered only by full GC — binary references accumulate.
- `erlang:garbage_collect(Pid)` — force GC on a specific process.
- `spawn_opt(Fun, [{fullsweep_after, 0}])` — force full sweep on next GC; use for processes with large transient binaries.
- `erlang:memory()` — returns `[{total,...},{processes,...},{processes_used,...},{system,...},{atom,...},{atom_used,...},{binary,...},{code,...},{ets,...}]`.

---

## Part 6: Releases

### Release Concepts

A release is: all OTP applications + their dependencies + ERTS binaries + boot/config files.

**Release types:**
- Basic target: start with `erl -s Module`; avoid in production.
- Simple target: has a boot file; minimal deployment.
- Embedded target: full daemon with `run_erl`/`to_erl`; recommended for production.

### Release Directory Structure

```
RelName-Vsn/
    lib/
        App1-Vsn1/     (ebin/, priv/, ...)
        App2-Vsn2/
        ...
    erts-ErtsVsn/
        bin/           (erl, erlexec, erlc, epmd, escript, ...)
    releases/
        RelVsn/        (.boot, .rel, .config, relup)
        start_erl.data
    bin/
        start          (shell script)
        start_erl      (shell script)
        run_erl        (pipe daemon)
        to_erl         (attach to daemon)
```

### Release Resource File (.rel)

```erlang
{release,
    {RelName, RelVsn},
    {erts, ErtsVsn},
    [
        {kernel, "4.1.1"},
        {stdlib, "2.7"},
        {sasl, "2.6.1"},
        {AppName, AppVsn},
        {AppName, AppVsn, Type},
        {AppName, AppVsn, IncludedApps},
        {AppName, AppVsn, Type, IncludedApps}
    ]
}.
```

Application type in `.rel`: `permanent` (default), `transient`, `temporary`, `load` (load only, don't start), `none` (ignore).

### systools

**Generate boot files:**
```erlang
systools:make_script(RelName, Options)
%% Options: src_tests, {path, DirList}, local, {variables, [{Prefix, Var}]},
%%          {outdir, Dir}, exref, silent, no_dot_erlang, no_warn_sasl,
%%          warnings_as_errors
```
Generates `RelName.script` (text) and `RelName.boot` (binary).

**Sanity checks performed by make_script:**
- Dependency consistency across applications.
- `kernel` and `stdlib` must be `permanent`.
- No duplicate registered process names.
- All module `.beam` files present.

**Convert script to boot:**
```erlang
systools:script2boot(FileName)
```

**Create release tarball:**
```erlang
systools:make_tar(RelName, Options)
%% Options: {dirs, IncDirList}, {path, DirList}, {erts, Dir},
%%          {outdir, Dir}, exref, src_tests, silent
```

**Generate relup:**
```erlang
systools:make_relup(RelName, UpFromList, DownToList, Options)
%% Options: {path, DirList}, {outdir, Dir}, restart_emulator,
%%          silent, noexec, warnings_as_errors
```

### .script File Commands (Reference)

| Command | Purpose |
|---|---|
| `preLoaded` | List of pre-loaded modules |
| `progress` | Log progress message |
| `path` | Set code paths |
| `primLoad` | Load modules at startup |
| `kernel_load_completed` | Signal kernel load done |
| `{kernelProcess, Name, {M,F,A}}` | Start kernel process |
| `{apply, {M,F,A}}` | Apply function |

### Start Script Setup (Embedded Target)

1. Copy `start.src` → `start`, `start_erl.src` → `start_erl`.
2. Replace `%FINAL_ROOTDIR%` with the actual root directory path.
3. Copy `run_erl` and `to_erl` to `bin/`.
4. Create `releases/start_erl.data` containing: `ErtsVsn RelVsn` (space-separated).

**Start the system:** `bin/start`
**Attach to running system:** `bin/to_erl /tmp/` (or wherever the pipe is)
**Detach:** `Ctrl-d` (NOT `Ctrl-c a`, which kills the node)

### heart

External OS process that monitors the BEAM VM. If the VM hangs or crashes, heart executes the restart command.

- `-heart` flag enables heart.
- `HEART_COMMAND` — shell command to restart the system (default: start script).
- `HEART_BEAT_TIMEOUT` — seconds between heartbeats (default 60).
- `ERL_CRASH_DUMP_SECONDS` — `0` = no crash dump, `-1` = wait forever, `N` = N seconds.
- `heart:set_cmd(Cmd)` — change restart command at runtime.
- `heart:get_cmd()` — retrieve current restart command.

### erl Emulator Flags (+)

| Flag | Effect |
|---|---|
| `+Bc` | Disable break handler kill; restart shell instead of VM kill on Ctrl-c |
| `+Bd` | Simple Ctrl-c kill (no shell) |
| `+Bi` | Ignore Ctrl-c completely |
| `+e Num` | ETS table limit |
| `+P Num` | Process limit (default 262144) |
| `+Q Num` | Port limit (default 65536) |
| `+t Num` | Atom limit (default 1048576) |
| `+R Rel` | Backward compatibility mode |
| `+S N` | Number of schedulers |

### erl Application Flags (-)

| Flag | Effect |
|---|---|
| `-Application Key Value` | Override application env var |
| `-args_file FileName` | Read args from file |
| `-async_shell_start` | Don't wait for shell init |
| `-boot FileName` | Use named boot file |
| `-config FileName` | Load sys.config file |
| `-connect_all false` | Disable auto full-mesh |
| `-detached` | Start in background |
| `-heart` | Enable heart monitor |
| `-hidden` | Hidden node |
| `-mode interactive\|embedded` | Code loading mode |
| `-name / -sname` | Long/short node name |
| `-pa / -pz` | Prepend/append to code path |
| `-remsh Node` | Remote shell to node |
| `-shutdown_time Time` | Max shutdown time ms |
| `-s / -run Module Fun` | Call on startup |
| `-eval Expr` | Eval Erlang expression on startup |

### init Module

- `init:restart/0` — restart the node (reloads all apps from boot file).
- `init:reboot/0` — stop Erlang, return to OS; OS/heart may restart.
- `init:stop/0` — graceful shutdown.
- `init:get_status/0` — `{InternalStatus, ProvidedStatus}`.
- `init:get_arguments/0` — all flags as `[{Flag, [Values]}]`.
- `init:get_argument(Flag)` — specific flag values.
- `init:get_plain_arguments/0` — non-flag arguments.

### rebar3 Commands

| Command | Effect |
|---|---|
| `rebar3 new release Name` | Create release project skeleton |
| `rebar3 compile` | Compile sources |
| `rebar3 shell` | Start development shell with app loaded |
| `rebar3 release` | Build development release |
| `rebar3 as prod release` | Build production release |
| `rebar3 as prod tar` | Build production tarball |
| `rebar3 relup` | Generate relup file |
| `rebar3 deps` | Fetch dependencies |

**rebar.config structure:**
```erlang
{erl_opts, [debug_info]}.
{deps, []}.
{relx, [
    {release, {RelName, "Vsn"}, [App1, sasl]},
    {sys_config, "./config/sys.config"},
    {vm_args, "./config/vm.args"},
    {dev_mode, true},
    {include_erts, false},
    {extended_start_script, true}
]}.
{profiles, [
    {prod, [{relx, [{dev_mode, false}, {include_erts, true}]}]}
]}.
```

**rebar3 release commands:** `console` (interactive shell), `start` (daemon), `attach` (to_erl attach), `stop` (graceful shutdown).

### Erlang/OTP File Types

| Extension | File Type | Description |
|---|---|---|
| `.erl` | Erlang module | Source code |
| `.beam` | Compiled module | Compiled for BEAM VM |
| `.app` | Application resource | App configuration |
| `.appup` | Application upgrade | Per-app upgrade/downgrade instructions |
| `.rel` | Release resource | App versions in a release |
| `.relup` | Release upgrade | Upgrade instructions for release handler |
| `.script` | Start script | Text format boot commands |
| `.boot` | Binary start script | Binary version of .script |
| `.config` | Configuration | Environment variable overrides |

---

## Part 7: Hot Code Upgrades

### Code Change Model

- BEAM holds at most two versions of each module: current and old.
- Processes using old code continue until: they make a fully qualified call (`?MODULE:Fun()`), or old code is purged.
- Loading a third version immediately purges the second (old), killing any processes still on it.
- `code:purge(Module)` — force purge old version.
- `code:soft_purge(Module)` — purge only if no processes are running old version.
- `beam_lib:md5(BeamFile)` — get module MD5.

### Triggering Code Change in gen_server

```erlang
Module:code_change(OldVsn, State, Extra) ->
    {ok, NewState} | {error, Reason}
%% OldVsn = version string for upgrade; {down, Vsn} for downgrade
```

### Triggering Code Change in gen_fsm

```erlang
Module:code_change(Vsn, StateName, LoopData, Extra) ->
    {ok, NewStateName, NewLoopData} | {error, Reason}
%% Vsn = version string for upgrade; {down, Vsn} for downgrade
```

### Application Upgrade File (.appup)

```erlang
{"NewVsn",
    [{"OldVsn1", [UpgradeInstructions]},
     {"OldVsn2", [UpgradeInstructions]},
     {binary_regex, [UpgradeInstructions]}],
    [{"OldVsn1", [DowngradeInstructions]},
     {"OldVsn2", [DowngradeInstructions]}]
}.
```

Versions can be strings or regular expressions as binaries: `<<"1\\..*">>`.

### High-Level appup Instructions

| Instruction | Effect |
|---|---|
| `{update, Mod}` | Soft purge, load new code, resume |
| `{update, Mod, supervisor}` | For supervisor modules |
| `{update, Mod, {advanced, Extra}}` | Calls code_change with Extra |
| `{update, Mod, DepMods}` | With dependent module list |
| `{update, Mod, Change, PrePurge, PostPurge, DepMods}` | Full form |
| `{load_module, Mod}` | Load new code without code_change |
| `{add_module, Mod}` | Load a brand new module |
| `{delete_module, Mod}` | Remove a module |
| `{add_application, App}` | Start a new application |
| `{remove_application, App}` | Stop an application |
| `{restart_application, App}` | Stop and restart an application |

**PrePurge / PostPurge values:** `brutal_purge` (default — immediately kill processes on old code) or `soft_purge` (wait for processes to upgrade naturally; fail if any remain).

### Release Upgrade File (.relup)

```erlang
{"NewVsn",
    [{"OldVsn", Description, [LowLevelInstructions]}],
    [{"OldVsn", Description, [LowLevelInstructions]}]
}.
```

### Low-Level relup Instructions

| Instruction | Effect |
|---|---|
| `{load_object_code, {App, Vsn, Mods}}` | Load .beam files into memory |
| `point_of_no_return` | All prior steps are reversible; past this point, commit |
| `{load, {Mod, Pre, Post}}` | Make loaded code current; Pre/Post are purge strategies |
| `{remove, {Mod, Pre, Post}}` | Make current code old |
| `{purge, Mods}` | Purge old code from specified modules |
| `{suspend, [Mod\|{Mod,Timeout}]}` | Suspend processes; call their code_change on resume |
| `{resume, Mods}` | Resume suspended processes |
| `{code_change, [{Mod, Extra}]}` | Trigger code_change in suspended processes |
| `{code_change, Mode, [...]}` | Mode: `up` or `down` |
| `{apply, {M,F,A}}` | Execute arbitrary function |
| `{stop, Mods}` | Stop processes |
| `{start, Mods}` | Start stopped processes |
| `{sync_nodes, Id, NodeList\|{M,F,A}}` | Synchronize upgrade across nodes |
| `restart_new_emulator` | First instruction when upgrading ERTS |
| `restart_emulator` | Last instruction for non-core upgrades |

### release_handler API

```erlang
release_handler:create_RELEASES(RootDir, ReleasesDir, RelFile, AppDirs)
release_handler:unpack_release(RelName)        %% untar and validate
release_handler:install_release(Vsn)           %% run upgrade instructions
release_handler:install_release(Vsn, Opts)
    %% Opts: {error_action, restart|reboot}, {suspend_timeout, T},
    %%       {code_change_timeout, T}, {update_paths, Bool}
release_handler:check_install_release(Vsn)     %% dry run
release_handler:make_permanent(Vsn)            %% survive restart
release_handler:remove_release(Vsn)            %% delete old release
release_handler:reboot_old_release(Vsn)        %% reboot to a previous release
release_handler:which_releases/0               %% list all releases
release_handler:which_releases(Status)         %% filter by status
```

**Release states:** `unpacked` → `current` → `permanent`. After a new permanent release, the previous one becomes `old`.

### Upgrading Records

Records are tuples at runtime. In `code_change`, pattern match using tuple syntax:
```erlang
code_change(_Vsn, State, _Extra) ->
    OldRecord = State#old_rec{},  %% won't work for incompatible shapes
    %% Instead, match as tuple:
    {old_rec, Field1, Field2} = State,
    NewState = #new_rec{field1 = Field1, field2 = Field2, new_field = default},
    {ok, NewState}.
```

For Mnesia tables with record changes: `mnesia:transform_table(Table, Fun, NewFieldList)` or `mnesia:transform_table(Table, Fun, NewFieldList, NewRecordName)`.

### Upgrading Special Processes

Add `system_code_change/4` callback:
```erlang
Module:system_code_change(LoopData, Module, Vsn, Extra) ->
    {ok, NewLoopData}
```

### Tools

- **relflow** — automated `.appup` generation tool; infers upgrade instructions from module changes.
- `rebar3 relup` — generates `.relup` from existing `.appup` files.

---

## Part 8: Distributed System Architecture

### Node Classification

**Node types:**
- **Front-end nodes** — external connectivity; gateway to the cluster; protocol translation; stateless or session-only state.
- **Logic/back-end nodes** — business logic; stateful or stateless depending on design.
- **Service nodes** — databases, authentication, payment, external API proxies.
- **OAM nodes** — operations, administration, maintenance; monitoring, alarm aggregation.

**Node family:** Nodes running the same OTP release, offering the same services.
**Cluster:** Multiple node families working together.
**System:** Multiple clusters.

### Distributed Erlang Limitations

- Fully meshed topology — every node connects to every other.
- ~70–100 node limit before bottlenecks dominate.
- At 100 nodes: 5050 TCP connections.
- Single-process bottlenecks: `rex` (remote execution), `net_kernel` (connection management).
- Solutions: hidden nodes as gateways between clusters, `-connect_all false`, gen_rpc for high-throughput RPC.
- `erlang:system_monitor(Pid, [busy_dist_port])` — detect overloaded distribution ports.

### Riak Core

Framework for building distributed systems with consistent hashing:
- **Vnodes** (virtual nodes): typically 256 per cluster.
- **Physical nodes:** typically 15–20; each owns a portion of the hash ring.
- **Hash function:** SHA-1, 160-bit keyspace.
- **Replication factor N:** default 3 — data stored on N consecutive vnodes.
- **Write quorum W:** default `N/2+1 = 2` — minimum nodes that must acknowledge a write.
- **Read quorum R:** default `N/2+1 = 2` — minimum nodes that must respond to a read.
- **Hinted handoffs:** if a target vnode is unavailable, a neighboring vnode stores the data temporarily and delivers it when the target returns.
- **Sloppy quorums:** allow hinted handoffs to satisfy quorum requirements.
- **Dotted version vectors (DVVs):** conflict tracking that accurately handles concurrent updates.
- **Gossip protocol:** nodes exchange ring state and membership information periodically.

### SD Erlang (Scalable Distributed Erlang)

Addresses the full-mesh scaling limit:
- **s_groups:** partition the node namespace; only nodes in the same group share a full mesh.
- **Gateway nodes:** members of multiple s_groups; bridge communication between groups.
- **Semi-explicit placement:** define where processes run using node attributes.
- **Node attributes:** metadata for describing node capabilities and roles.
- **Communication distances:** quantified cost for inter-group vs intra-group communication.

### gen_rpc

High-throughput RPC library:
- >60,000 RPC calls/sec.
- Uses connection pools (Poolboy) per destination node.
- Avoids the rex single-process bottleneck.

### Gproc

Process registry by Ulf Wiger:
- Global process registration with match specs.
- Properties, counters, aggregated counters.
- Distributed mode with gossip-based synchronization.

### Interface Design Process

Walk through all use cases and for each function:
1. Define function signatures.
2. Define argument types and data model.
3. Identify which calls reach other nodes.
4. Identify destructive operations (state mutations).
5. Define return values including error cases.
6. Choose retry strategy for each call.
7. Choose data sharing strategy consistent with the retry strategy.

### Distributed Computing Fallacies (Deutsch)

1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. Topology doesn't change.
6. There is one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

---

## Part 9: Availability and Fault Tolerance

### Availability Definitions

- **Availability** = uptime as a percentage including planned maintenance.
- **99.999% availability** = ~5 minutes downtime per year.
- **Fault tolerance:** predictable, defined behavior under failure (crashes, network partitions, hardware faults).
- **Resilience:** ability to recover quickly (heartbeat restarts, redundant hardware).
- **Reliability:** no single point of failure; requires ≥2 of everything (prefer 3); data centers ≥200–300 miles apart.

### Delivery Guarantees

**At most once:**
- Fire and forget; no acknowledgment.
- Cheapest; acceptable for logging, metrics, non-critical notifications.
- May lose messages.

**At least once:**
- Monitor + retry on error/timeout.
- More expensive; requires idempotent operations at the receiver.
- May deliver duplicates.

**Exactly once:**
- Assign unique sequence IDs to requests.
- Receiver tracks IDs; rejects duplicates.
- Reservation + identifier pattern: reserve a slot, get ID, commit with ID.
- Hardest; most expensive; required for financial transactions.

**Idempotence:** An operation is idempotent if applying it multiple times produces the same result as applying it once.

### Data Sharing Strategies

**Share nothing:**
- Each node is completely independent; no shared state.
- Linearly scalable.
- Node failure loses all state on that node.
- All routing must go to the correct node (session affinity).

**Share something:**
- Partial replication (e.g., session state but not shopping cart).
- Tradeoff between scalability and fault tolerance.
- Must handle merging after partitions.
- Suitable for stateful session data with defined failover rules.

**Share everything:**
- Primary-primary replication across all nodes.
- Most reliable; any node can handle any request.
- Least scalable; distributed transactions required.
- Required for money transfers, stock trades, inventory management.

### Consistency Models

| Model | Guarantee | Cost |
|---|---|---|
| Eventual consistency | Reads may be stale; data converges eventually | Lowest |
| Monotonic read | A client never sees data older than what it previously read | Low |
| Monotonic write | A client's writes are applied in order | Low |
| Read-your-own-writes | After a write, subsequent reads from same client see the write | Medium |
| Consensus (Paxos/ZAB/Raft) | Strong consistency; all nodes agree | High |

### CAP Theorem

- **Consistency** (C): all nodes see the same data at the same time.
- **Availability** (A): every request gets a response.
- **Partition Tolerance** (P): the system continues operating despite network partitions.
- In a distributed system, partitions are inevitable → choose C vs A.
- Most web systems choose AP (eventual consistency).
- Financial systems choose CP (consistency at the cost of availability).

### Back-off Algorithms

Use back-off between retries to prevent cascading failures and thundering herd:
- **Fibonacci:** 1, 2, 3, 5, 8, 13, 21 seconds...
- **Exponential:** 1, 2, 4, 8, 16, 32 seconds...
- **Random:** random interval within a range.
- Always cap at a maximum (e.g., 60 seconds or 300 seconds).
- Add jitter (random ±10%) to prevent synchronized retry storms.

---

## Part 10: Scalability

### Vertical vs Horizontal Scaling

**Vertical scaling (scale up):**
- Bigger hardware (more CPU, RAM, faster disks).
- Limits: cost grows super-linearly; single point of failure; multicore diminishing returns (Amdahl's Law).
- Use for: database nodes, stateful services that are hard to shard.

**Horizontal scaling (scale out):**
- More commodity nodes.
- Enables elasticity: add/remove nodes at runtime.
- Preferred for: stateless front-end and logic nodes.
- Requirement: nodes must be loosely coupled, independently deployable.

### Amdahl's Law

```
S(N) = 1 / ((1-P) + P/N)
```
- `S(N)` = speedup with N processors.
- `P` = fraction of work that can be parallelized.
- As N → ∞: maximum speedup = `1/(1-P)`.
- With 5% sequential code (P=0.95): maximum speedup = 20x regardless of core count.
- Implication: eliminate sequential bottlenecks before adding nodes.

### Elasticity

- Ability to add/remove nodes at runtime without downtime.
- Requirements: nodes must register/deregister with a discovery mechanism; clients must handle node failures transparently; no hard-coded node lists.

### NIFs (Native Implemented Functions)

- C functions called directly from Erlang.
- Execute on scheduler threads (not a separate thread pool).
- A NIF that crashes kills the entire BEAM VM.
- Must run in <1–2ms or preempt using `enif_schedule_nif()`.
- Use dirty scheduler (`ERL_NIF_DIRTY_JOB_CPU_BOUND` or `ERL_NIF_DIRTY_JOB_IO_BOUND`) for long-running work.
- NIFs bypass the reduction system — a long NIF blocks its scheduler.

### Capacity Planning

**Metrics to measure:**
- Throughput: requests/second or MB/second.
- Latency: time per request (average, 50th, 95th, 99th percentile).
- Latency and throughput are inversely related under load.

**Capacity testing types:**
| Type | Description | Goal |
|---|---|---|
| Soak test | Sustained load at expected peak for 24h+ | Detect slow degradation, memory leaks |
| Spike test | Sudden surge to peak load | Detect failure modes under bursts |
| Stress test | Load beyond expected maximum | Find breaking points and bottlenecks |
| Load test | Load at or near the limit for 24h+ | Validate stability at operating limits |

**Balanced system behavior (Erlang/BEAM):**
- Under increasing load: throughput remains constant, latency increases.
- This is correct behavior — the system degrades gracefully instead of crashing.
- Incorrect behavior: both throughput and latency degrade simultaneously.

**Node type classification:**
- **CPU-bound:** limited by processing power; add more cores or nodes.
- **Memory-bound:** limited by RAM; optimize data structures, add RAM, or shard.
- **I/O-bound:** limited by disk or network; use async I/O, caching, or dedicated I/O nodes.

**Redundancy rule:** Run 3 nodes at 66% capacity each — any one node can fail with the other two absorbing the load at 100% capacity.

### Finding Bottlenecks

**Key diagnostic commands:**
- `erlang:memory()` — memory breakdown by category.
- `i()` — shell command showing all processes, message queue lengths, memory.
- `regs()` — show all registered processes.
- `etop` — top-like process monitor.
- `percept` — concurrency profiling.
- `observer` — GUI tool for VM inspection.
- `erl +S N` — run with fewer schedulers to stress test bottlenecks on less powerful config.

**Synchronous vs asynchronous calls for flow control:**
- Problem: async casts to a slow consumer build up an unbounded mailbox.
- BEAM penalizes senders with increased reduction costs when mailbox is large — insufficient under sustained overload.
- Solution: use synchronous `gen_server:call` even when no reply is needed; producer blocks until consumer acknowledges.
- Effect: throughput decreases, but the system remains stable and predictable.
- Alternative: batch processing; move work to the producer process where possible (e.g., format log entries in the producer).

### System Blueprint

- **Resource blueprint:** hardware/cloud specs, network topology, load balancers, firewalls.
- **Cluster blueprint:** node families, node ratios, connectivity between families; defines how to scale in/out while maintaining balance.
- **System blueprint:** combination of resource and cluster blueprints; the complete deployment specification.

---

## Part 11: Load Regulation and Backpressure

### Definitions

**Backpressure:** Rejecting requests when capacity is exceeded. The sender is told to stop — the system says "no room." Maintains throughput and latency at the expense of rejecting some requests.

**Load regulation:** Queuing requests when capacity is temporarily exceeded. Requests are held and processed as fast as the system can handle them. Maintains no loss at the expense of increasing latency.

**When to use which:**
- Load regulation: absorb short peaks; when dropping requests is unacceptable.
- Backpressure: prevent queue from growing unboundedly; when latency SLAs must be maintained.
- In practice: use load regulation until the queue limit is reached, then apply backpressure.

### Little's Law

```
L = λW
```
- `L` = queue length (concurrent requests in flight).
- `λ` = arrival rate (requests/second).
- `W` = response time (seconds per request).

Rearranged: `W = L / λ`

Implications:
- To reduce response time: either reduce queue length (backpressure) or reduce `L` by increasing throughput (remove bottlenecks).
- You cannot control `λ` (arrival rate); you can control `L` (queue limit) and throughput.

### Token Bucket Algorithm (Safetyvalve)

- Tokens added to bucket at a configured rate per poll interval.
- Each request consumes one token.
- Maximum bucket size limits burst size.
- When bucket is empty, requests are queued (up to queue limit) or rejected.
- Parameters: poll rate, tokens per poll, max bucket size, max queue size, max concurrent tasks.

### Jobs (Ulf Wiger)

- Queuing framework with multiple named queues.
- Per-queue configuration: throughput rate, max concurrent requests, job type.
- Queue strategies: FIFO, LIFO.
- Queues can be added/modified at runtime.
- Sampling: monitors memory usage and Mnesia load; dampens scheduling rate when thresholds exceeded.
- Dampening removed when sampled values return to normal.
- Distributed mode: propagates load status across nodes.

### Safetyvalve

- Simpler than Jobs; focused on protecting against overload.
- Multiple queues, each with token bucket configuration.
- Less overhead; prefer when you need basic rate limiting without complex scheduling.

---

## Part 12: Monitoring and OAM

### OAM Architecture

**OAM = Operations, Administration, and Maintenance.**

Design principle: put OAM functionality in a dedicated OAM node (or node pair for redundancy). This:
- Reduces overhead on front-end/logic/service nodes.
- Allows the production system to continue if the OAM node fails.
- Provides a hub for connecting to external monitoring infrastructure.

Non-critical OAM functions: metrics collection, log aggregation, alarm management, config management.

Critical OAM functions (embedded in production nodes): liveness check, critical alarms, basic health indicators.

External monitoring stack examples: Graphite, Cacti, Nagios, Chef, Capistrano, Splunk, Loggly, NewRelic.

Protocols: SNMP/MIBs, YANG/NETCONF, REST, WebSockets.

### Logs

**Purposes:** tracing, debugging, auditing, compliance, billing.

**Log levels:** debug, info, notice, warning, error (standard); critical, alert, emergency (additional in Lager).

**Design rules:**
1. Assign a unique request ID when an external request enters the system. Propagate it through all log entries related to that request.
2. Unique IDs must be consistent across services and nodes — use them to link log entries.
3. Do not mix business logs with SASL logs.
4. Log incoming and outgoing requests with latency and any external-system request IDs.
5. Store information once; link via unique IDs (relational log model).
6. Log at the boundaries of state changes, not for every internal operation.
7. Identify what is debug-only; disable verbose logging in production.
8. Always log Erlang shell interactions in production — operator errors cause outages.
9. Log code load/purge events, node restarts, crash dump saves.
10. Use append-only files; consider offline storage, SaaS log providers (Loggly, Splunk).
11. Treat logs as a sequence of state transitions (FSM model): each log entry is a state, transitions are business logic decisions.

**Anti-patterns:**
- Logging millions of system_monitor events to disk (disk space exhaustion).
- Mixing SASL and business logs.
- No unique IDs — cannot correlate across nodes.
- Single huge log file — becomes a bottleneck and hard to query.

**Lager:** Popular Erlang logging framework. Features: multiple log levels with per-level handlers, logrotate/syslog integration, overload protection (async→sync based on mailbox size), sink abstraction for routing critical entries.

### Metrics

**Types:**
- **Counter:** monotonically increasing integer. Reset on restart. Useful for totals (total logins, total errors).
- **Gauge:** current value at a point in time. Can go up or down. Useful for current sessions, current memory, queue depth.
- **Histogram:** statistical distribution of measurements (latency, request size). Shows mean, min, max, percentiles.
- **Meter:** rate of events per unit time; uses exponentially weighted moving averages to smooth spikes.
- **Spiral:** sliding window counter; shows rate in the last N seconds/minutes.

**What to collect:**
- OS level: CPU, disk I/O, network I/O, file descriptor usage.
- BEAM level: `erlang:memory()` (total, processes, binary heap, atom table, ETS, code), scheduler utilization, GC rate, message queue lengths.
- Application level: active sessions, requests/sec, request latency (by type), error rates.
- Business level: conversion rates, transaction volumes, API call counts by endpoint.

**Tools:**
- `ets:update_counter/3` — atomic counter in ETS (watch for global lock contention).
- **folsom** — metrics library for Erlang with counters, gauges, histograms, meters, spirals.
- **exometer** — more complete metrics framework; supports probes (stateful samplers), exporters to Graphite, OpenTSDB, AMQP, StatsD, SNMP.

**Exometer reporters:** Graphite, OpenTSDB (Telnet), AMQP, StatsD, SNMP, or custom.

### Alarms

**Lifecycle:** raised (active) → cleared. Raised when condition manifests; cleared when condition resolves.

**Alarm severities:** cleared, indeterminate, warning, minor, major, critical.

**Alarm types:**
- **Threshold-based:** alarm fires when a metric crosses a limit (disk 80% full, memory > N GB).
- **State-based:** alarm fires when a state change occurs (node down, external API unreachable, door opened).

**SASL alarm handler:** `alarm_handler:set_alarm({Id, Desc})` / `alarm_handler:clear_alarm(Id)`. Basic; no severity; no deduplication.

**Elarm:** Production alarm manager. Features: configurable severities and actions, handlers for email/SMS/Nagios/PagerDuty, operator acknowledgment and notes, alarm event log, query and filter APIs.

**False positives:** Alarms that fire for non-issues. Cause: overly sensitive thresholds. Effect: alarm fatigue; real alarms get ignored. Fix: tune thresholds based on observed normal behavior.

**False negatives:** Real problems that don't trigger alarms. Cause: missing coverage or wrong thresholds. Fix: after every incident, identify which alarm should have fired and add/adjust it.

**What to alarm on (minimum):**
- Node down / unreachable.
- External API/DB unreachable.
- Disk > 80%, 90%, 95% full.
- Memory > N% used (calibrate to observed normal).
- Process message queue length > threshold.
- No requests processed in the last N minutes (frozen counter alarm).
- Corruption of `.beam`, `.boot`, `.app`, `sys.config` files.

### Preemptive Support Automation

Three types:
1. **Proactive support:** External probes simulate user requests; detect outages before users do. Run probes outside your network perimeter — internal probes miss network/firewall issues.
2. **Preemptive support:** Analyze metrics/alarms/logs to predict service disruptions; trigger automated corrective actions before failure.
3. **Self-support:** Tools and diagnostic procedures triggered by proactive/preemptive automation.

**Examples of automated preemptive actions:**
- Disk 80% full → compress old logs.
- Disk 90% full → change log wraparound config, disable non-critical logs.
- Disk 100% full → delete non-critical files.
- Memory growing → enable load regulation/backpressure.
- Active sessions increasing → deploy additional nodes, reconfigure load balancers.
- Log mailbox growing (Lager) → switch from async to sync log calls.

---

## Part 13: System Design Process (10-Step Framework)

The complete design process for scalable, highly available Erlang/OTP systems:

1. **Split functionality into standalone nodes.** Separate by: function type (front-end/logic/service), resource type (CPU-bound/memory-bound/I/O-bound), scalability requirements.

2. **Choose a distributed architectural pattern.** Options: distributed Erlang (small clusters), Riak Core (consistent hashing, self-healing), SD Erlang (large clusters, s_groups), SOA/microservices (heterogeneous languages), P2P (decentralized).

3. **Choose network protocols.** Within small clusters: distributed Erlang. Between clusters or through DMZ: sockets/SSL/REST. For high-throughput RPC: gen_rpc. Across the enterprise: REST, AMQP, custom binary protocols.

4. **Define interfaces, state, and data model.** Walk all use cases; design function signatures; identify state ownership; model data structures.

5. **Choose retry strategy per interface function.** At most once / at least once / exactly once. Decision factors: idempotence, cost of duplication vs cost of loss.

6. **Choose data sharing strategy.** Share nothing / share something / share everything. Must be consistent with the retry strategy — at-least-once with share-nothing requires idempotent consumers.

7. **Design the system blueprint.** Define node ratios for balanced operation. Ensure no single point of failure. Validate with capacity testing (soak, spike, stress, load tests). Build cluster blueprint + resource blueprint → system blueprint.

8. **Apply backpressure and load regulation.** Identify throughput limits. Define queue sizes and rejection thresholds. Implement Jobs or Safetyvalve. Protect third-party APIs from overload. Use synchronous calls to naturally limit producers.

9. **Define OAM: alarms, logs, metrics.** Define business-specific metrics. Log state transitions with unique IDs. Define alarm thresholds per system behavior (not generic). Deploy OAM node.

10. **Apply support automation.** Implement external health probes. Define automated responses to common alarms. Build runbooks for manual intervention.

---

## Quick Reference: Key Formulas and Rules

**Amdahl's Law:** `S(N) = 1 / ((1-P) + P/N)` — max speedup with N processors.

**Little's Law:** `L = λW` — queue length = arrival rate × response time.

**Availability:** `uptime / (uptime + downtime) × 100%`. Five nines = 99.999% = ~5 min/year.

**Redundancy rule:** Run N+1 nodes at ≤ `1/(N+1) × 100%` capacity each. For N=2: 3 nodes at 66%.

**OTP two-version limit:** At most old + current version loaded simultaneously.

**Fibonacci back-off sequence:** 1, 1, 2, 3, 5, 8, 13, 21, 34, 55 seconds (cap at maximum).

**Default gen_server timeout:** 5000ms — always set explicitly, never use `infinity` blindly.

**Distributed Erlang mesh limit:** ~70–100 nodes before bottlenecks dominate.

**NIF execution limit:** <1–2ms or use `enif_schedule_nif()` / dirty schedulers.

---

## Quick Reference: Decision Tables

### Which behavior to use?

| Need | Behavior |
|---|---|
| Client-server, request-reply | gen_server |
| Finite state machine with named states | gen_fsm |
| Publish-subscribe, multiple independent handlers | gen_event |
| Dynamic child process pool | supervisor with simple_one_for_one |
| Structured process with OTP integration but custom loop | Special process (proc_lib) |

### Which restart strategy?

| Need | Strategy |
|---|---|
| Children are independent | one_for_one |
| Children depend on each other; all must be consistent | one_for_all |
| Later children depend on earlier ones | rest_for_one |
| Many identical worker processes | simple_one_for_one |

### Which delivery guarantee?

| Situation | Strategy |
|---|---|
| Metrics, logging, non-critical notifications | At most once |
| Commands to idempotent services | At least once |
| Financial transactions, inventory mutations | Exactly once |

### Which consistency model?

| Situation | Model |
|---|---|
| Social feed, search results, recommendations | Eventual consistency |
| User session data (user sees own updates) | Read-your-own-writes |
| Bank balance, inventory count | Consensus (Paxos/Raft) |
| Write ordering within a session | Monotonic write |

### Which data sharing strategy?

| Need | Strategy |
|---|---|
| Maximum scalability, stateless nodes | Share nothing |
| Session-bound state, moderate scale | Share something |
| Strong consistency, financial data | Share everything |

---

*End of reference document. All content extracted from Designing for Scalability with Erlang/OTP (Cesarini & Vinoski, O'Reilly).*
