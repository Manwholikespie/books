# Programming Elixir ≥ 1.6 — Practitioner Reference

**Source:** Programming Elixir ≥ 1.6 by Dave Thomas (Pragmatic Bookshelf)
**Content type:** Technical/Prescriptive — operator's manual

---

## Central Thesis

Elixir is a functional, concurrent language built on the Erlang VM (BEAM). Its design rests on three pillars: immutability eliminates shared-state bugs; the actor model makes concurrency tractable without locks; OTP's supervision trees make fault-tolerant systems the default rather than the exception. The language is optimized for distributed, long-running services where the cost of downtime exceeds the cost of dropped-and-restarted requests.

---

## Part I: Language Mechanics

### 1. Pattern Matching

The `=` operator is a **match operator**, not assignment. The left side is a pattern; the right side is a value. Elixir attempts to make the left equal the right, binding variables as needed.

```elixir
{a, b} = {1, 2}        # a=1, b=2
[h | t] = [1, 2, 3]   # h=1, t=[2,3]
```

**Pin operator `^`** — forces use of the existing binding instead of rebinding:

```elixir
x = 1
^x = 1   # OK
^x = 2   # MatchError
```

**Wildcard `_`** — matches anything, binds nothing. Use `_name` to suppress unused-variable warnings while keeping intent legible.

**Pattern matching rules:**
- Patterns match left-to-right, top-to-bottom in multi-clause functions
- First matching clause wins; no fallthrough
- Unbound variables on the left are always bound; bound variables on the left must equal the right
- Patterns can be nested arbitrarily

**Anti-pattern:** Using `=` expecting assignment semantics. If the left pattern cannot match the right value, `MatchError` is raised at runtime.

---

### 2. Immutability

All values are immutable. "Modifying" a data structure returns a new structure. The VM uses **structural sharing**: unchanged sub-structures are shared, not copied, so memory overhead is bounded.

**Why immutability:** eliminates an entire class of concurrency bugs (shared mutable state, race conditions, lock management). Functions that transform data are trivially composable and testable.

**Consequence:** no in-place updates. Every operation on a list or map produces a new list or map. GC handles reclamation.

---

### 3. Value Types

| Type | Syntax | Notes |
|------|--------|-------|
| Integer | `1`, `1_000`, `0xFF`, `0b1010`, `0o777` | Arbitrary precision |
| Float | `1.0`, `1.0e10` | IEEE 754 double |
| Atom | `:ok`, `:error`, `MyModule` | Interned; module names are atoms |
| Range | `1..10`, `1..10//2` | Inclusive; third element is step (≥1.12) |
| Regex | `~r/pattern/opts` | PCRE; compiled at parse time |
| Boolean | `true`, `false` | Aliases for atoms `:true`, `:false` |
| nil | `nil` | Alias for atom `:nil` |

**Atom limits:** atoms are never GC'd; creating atoms dynamically from untrusted input is a DoS vector. Use `String.to_existing_atom/1` rather than `String.to_atom/1`.

---

### 4. System Types

| Type | Created by | Purpose |
|------|-----------|---------|
| PID | `spawn/1,3` | Process identifier |
| Port | `Port.open/2` | External OS process interface |
| Reference | `make_ref/0` | Unique opaque token |

PIDs and references are first-class values, can be stored in data structures and sent across nodes.

---

### 5. Collection Types

#### Tuples
- Fixed-size, contiguous in memory
- O(1) index access, O(n) copy-on-write update
- Idiom: small, heterogeneous, positionally significant data; return values `{:ok, value}` / `{:error, reason}`

#### Lists
- Singly linked; head + tail pointer
- O(1) prepend, O(n) append, O(n) index access
- Pattern match with `[head | tail]`
- Recursive processing is idiomatic (and TCO-safe in tail position)

#### Keyword Lists
- List of `{atom, value}` 2-tuples; `[key: value]` is syntactic sugar
- Ordered, allows duplicate keys
- O(n) lookup
- **Use for:** function options (last argument convention allows omitting `[]`), DSL clauses where order/repetition matters

#### Maps
- Key-value store, any key type
- O(log n) access (HAMTs internally)
- `%{key => value}` for any key; `%{key: value}` shorthand for atom keys
- Pattern matching on maps is partial (subset match)
- **Use for:** structured data, configuration, passing records around

#### Structs
- Named map with compile-time-enforced shape
- `defstruct key: default_value`
- `%ModuleName{field: value}` — includes `__struct__` key
- Pattern match includes struct type check
- No protocol implementations by default (unless explicitly defined)
- **Use for:** domain entities, typed records

#### Binaries and Strings
- **Double-quoted string** = UTF-8 binary; type `binary`
- **Single-quoted string** = charlist = list of Unicode codepoints; type `[integer]`
- `<<byte::size(8), rest::binary>>` — binary pattern matching
- Heredoc: `"""..."""`
- String interpolation: `"hello #{expr}"`

**Anti-pattern:** Using single-quoted strings where binary strings are expected (or vice versa). They are not interchangeable. Use `to_string/1` or `to_charlist/1` to convert.

---

### 6. Keyword Lists vs Maps vs Structs — Decision Table

| Criterion | Keyword List | Map | Struct |
|-----------|-------------|-----|--------|
| Key type | Atoms only | Any | Atoms only |
| Ordered | Yes | No | No |
| Duplicate keys | Yes | No | No |
| Compile-time shape | No | No | Yes |
| Pattern matching | Partial (noisy) | Partial (clean) | Yes (type + fields) |
| Typical use | Options, DSL | General KV | Domain entities |
| Lookup cost | O(n) | O(log n) | O(log n) |

---

### 7. Sigils

| Sigil | Type | Interpolation |
|-------|------|--------------|
| `~r/pattern/opts` | Regex | Yes |
| `~R/pattern/opts` | Regex | No |
| `~s(string)` | String | Yes |
| `~S(string)` | String | No |
| `~c(chars)` | Charlist | Yes |
| `~C(chars)` | Charlist | No |
| `~w(words)` | Word list | Yes |
| `~W(words)` | Word list | No |
| `~D[yyyy-mm-dd]` | Date | — |
| `~T[hh:mm:ss]` | Time | — |
| `~N[datetime]` | NaiveDateTime | — |

Delimiters are interchangeable: `~r/.../`, `~r[...]`, `~r"..."`, `~r(...)`, `~r{...}`, `~r<...>`, `~r|...|`, `~r"""..."""`.

---

### 8. Anonymous Functions

```elixir
add = fn a, b -> a + b end
add.(1, 2)   # note the dot — distinguishes anon from named call
```

**Capture shorthand:**
```elixir
double = &(&1 * 2)
add    = &(&1 + &2)
greet  = &IO.puts/1       # captures named function by arity
```

**Closures:** anonymous functions close over variables in their defining scope. The closed-over value is the value at capture time.

**Multi-clause anonymous functions:**
```elixir
fizzbuzz = fn
  (0, 0, _) -> "FizzBuzz"
  (0, _, _) -> "Fizz"
  (_, 0, _) -> "Buzz"
  (_, _, x) -> x
end
```

---

### 9. Named Functions

```elixir
defmodule Greeter do
  def hello(name), do: "Hello, #{name}"
  defp secret, do: "private"
end
```

- `def` — public; `defp` — private (module-local)
- Multiple clauses with the same name/arity; matched top-to-bottom
- Guard clauses: `def func(x) when is_integer(x) and x > 0, do: ...`
- Default parameters: `def func(x, y \\ 0)` — generates two-arity and one-arity heads automatically

**Guard allowed functions:** `is_integer/1`, `is_atom/1`, `is_list/1`, `is_map/1`, `is_binary/1`, `is_nil/1`, `is_function/1,2`, `is_pid/1`, `is_port/1`, `is_reference/1`, `is_tuple/1`, `is_boolean/1`, `is_float/1`, `is_number/1`, `in/2`, comparison operators, arithmetic, `length/1`, `tuple_size/1`, `byte_size/1`, `bit_size/1`, `map_size/1`, `hd/1`, `tl/1`, `rem/2`, `abs/1`, `div/2`, `elem/2`, `node/0,1`, `round/1`, `trunc/1`, `floor/1`, `ceil/1`

**Anti-pattern:** Relying on pattern-match ordering across clause groups. Keep all clauses for a function together; Elixir warns when clauses are separated.

---

### 10. Pipe Operator

```elixir
result =
  "hello world"
  |> String.split()
  |> Enum.map(&String.capitalize/1)
  |> Enum.join(" ")
```

`|>` passes the left-hand result as the **first argument** of the right-hand call. Enables left-to-right composition of transformations.

**Anti-pattern:** Functions not designed with pipe-first argument convention break the pipeline and require a wrapper. When writing library functions, put the primary data argument first.

---

### 11. Module System

#### Directives (lexically scoped)

| Directive | Effect |
|-----------|--------|
| `import Module` | Bring functions into scope without qualification |
| `import Module, only: [func: arity]` | Selective import |
| `alias Module.Name` | Short alias — `Name` refers to `Module.Name` |
| `alias Module.Name, as: N` | Custom alias |
| `require Module` | Ensure module compiled before this module (needed for macros) |
| `use Module` | Calls `Module.__using__/1` macro in current module |

#### Module Attributes

```elixir
@moduledoc "Documentation string"
@doc "Function documentation"
@spec func(type) :: return_type
@name value   # compile-time constant; read with @name
```

Attributes are read-only at call time (their value is snapshot at the point of use). Multiple assignments to the same attribute name accumulate into a list if read after all assignments.

---

### 12. Lists — Functional Processing Patterns

**Recursive processing template:**
```elixir
def sum([]), do: 0
def sum([head | tail]), do: head + sum(tail)
```

**Tail-recursive template (accumulator pattern):**
```elixir
def factorial(n), do: _fact(n, 1)
defp _fact(0, acc), do: acc
defp _fact(n, acc), do: _fact(n - 1, acc * n)
```

Elixir TCO (tail-call optimization) requires the recursive call to be the final expression. Accumulator pattern converts non-tail-recursive functions to tail-recursive.

**List functions:**
- `hd/1`, `tl/1` — head/tail
- `Enum.map/2`, `Enum.filter/2`, `Enum.reduce/3`
- `List.flatten/1`, `List.zip/1`
- `++` (concat), `--` (difference)
- `in` operator for membership

---

### 13. Nested Data Structures

```elixir
get_in(person, [:address, :city])
put_in(person, [:address, :city], "Austin")
update_in(person, [:address, :zip], &String.trim/1)
get_and_update_in(person, [:age], fn age -> {age, age + 1} end)
```

Macro forms (compile-time path literals):
```elixir
person.address.city         # dot-access for known keys
put_in person.address.city, "Austin"
update_in person.address.zip, &String.trim/1
```

`Access.key/1`, `Access.elem/1`, `Access.at/1`, `Access.filter/1` — path elements for dynamic access.

---

### 14. Enum vs Stream

| Criterion | Enum | Stream |
|-----------|------|--------|
| Evaluation | Eager — executes immediately | Lazy — executes on demand |
| Intermediate collections | One per pipeline step | None until terminal |
| Memory | O(n) per step | O(1) regardless of chain length |
| Use case | Finite, small-to-medium collections | Large/infinite, or avoid intermediate allocation |
| Entry point | `Enum.*` | `Stream.*` or `Stream.resource/3` |

```elixir
# Eager — three passes, three lists
[1,2,3,4] |> Enum.map(&(&1*2)) |> Enum.filter(&(&1>4)) |> Enum.to_list()

# Lazy — single pass
[1,2,3,4] |> Stream.map(&(&1*2)) |> Stream.filter(&(&1>4)) |> Enum.to_list()

# Infinite stream
Stream.iterate(0, &(&1+1)) |> Enum.take(5)   # [0,1,2,3,4]
Stream.cycle([1,2,3])      |> Enum.take(7)   # [1,2,3,1,2,3,1]
Stream.unfold({0,1}, fn {a,b} -> {a, {b, a+b}} end) |> Enum.take(10)  # Fibonacci
```

`Stream.resource/3` — manage external resources (files, DB cursors): `start_fn`, `next_fn`, `after_fn`.

---

### 15. Comprehensions

```elixir
for x <- 1..5, y <- 1..5, x != y, do: {x, y}
```

- Multiple generators = cartesian product
- Filters are guard-like boolean expressions
- `into:` collects into a different collectable:

```elixir
for {key, val} <- %{a: 1, b: 2}, into: %{}, do: {key, val * 2}
```

**Bit-string generator:**
```elixir
for <<char <- "hello">>, do: char
```

---

### 16. Control Flow

```elixir
# if / unless
if condition, do: a, else: b
unless condition, do: a

# case — pattern match on a value
case value do
  pattern1 -> result1
  pattern2 when guard -> result2
  _ -> default
end

# cond — first truthy clause wins
cond do
  x > 10 -> "big"
  x > 0  -> "small"
  true   -> "zero or negative"
end

# with — chain matches; else handles first mismatch
with {:ok, a} <- step1(),
     {:ok, b} <- step2(a) do
  {:ok, a + b}
else
  {:error, _} = err -> err
end
```

**Anti-pattern:** Using exceptions for control flow. Elixir idiom is to return `{:ok, value}` / `{:error, reason}` tuples and pattern-match on them.

---

### 17. Mix — Project Management

```bash
mix new project_name                    # create project
mix new project_name --sup             # with OTP supervision
mix compile                            # compile
mix test                               # run tests
mix test test/my_test.exs:42           # specific test/line
mix deps.get                           # fetch dependencies
mix deps.compile                       # compile deps
mix docs                               # generate ExDoc HTML
mix escript.build                      # build CLI binary
mix release.init                       # Distillery setup
mix release --env=prod                 # production release
mix xref unreachable                   # dead code detection
mix xref callers Module                # find callers
mix xref graph --format dot            # dependency graph
```

**mix.exs structure:**
```elixir
defmodule MyApp.MixProject do
  use Mix.Project

  def project do
    [app: :my_app, version: "0.1.0", elixir: "~> 1.14",
     deps: deps()]
  end

  def application do
    [mod: {MyApp.Application, []}, extra_applications: [:logger]]
  end

  defp deps do
    [{:plug, "~> 1.14"}, {:jason, "~> 1.4"}]
  end
end
```

Version constraints: `"~> 1.4"` = `>= 1.4.0 and < 2.0.0`; `"~> 1.4.2"` = `>= 1.4.2 and < 1.5.0`.

---

### 18. Testing with ExUnit

```elixir
defmodule MyTest do
  use ExUnit.Case, async: true

  test "basic assertion" do
    assert 1 + 1 == 2
    refute 1 == 2
    assert_raise ArgumentError, fn -> raise ArgumentError end
    assert_in_delta 1.0, 1.001, 0.01
  end
end
```

**Setup and context:**
```elixir
setup do
  {:ok, conn: start_connection()}
end

test "uses connection", %{conn: conn} do
  assert conn != nil
end
```

**describe blocks** group related tests with scoped setup:
```elixir
describe "when list is empty" do
  setup do: [list: []]
  test "sum is 0", %{list: list}, do: assert Stats.sum(list) == 0
end
```

**Doctests:**
```elixir
defmodule MyMath do
  @doc """
  Adds two numbers.

  ## Examples

      iex> MyMath.add(1, 2)
      3
  """
  def add(a, b), do: a + b
end

# In test file:
defmodule MyMathTest do
  use ExUnit.Case
  doctest MyMath
end
```

**Property-based testing (StreamData):**
```elixir
defmodule MyPropertyTest do
  use ExUnit.Case
  use ExUnitProperties

  property "reversing twice yields original" do
    check all list <- list_of(integer()) do
      assert list |> Enum.reverse() |> Enum.reverse() == list
    end
  end
end
```

Add to mix.exs: `{:stream_data, "~> 0.5", only: :test}`

---

### 19. Logger

```elixir
require Logger
Logger.debug("message")
Logger.info("message")
Logger.warning("message")
Logger.error("message")
```

**Configuration (config/config.exs):**
```elixir
config :logger, level: :info   # compile-time purge below this level
```

Levels in order: `debug < info < warning < error`. Messages below the configured compile-time level are removed at compile time — zero runtime cost.

---

### 20. IEx Debugging

```elixir
require IEx
IEx.pry()                  # pause and open interactive shell at this point
```

```
break! Module.function/arity   # set breakpoint
break! Module.function/arity, quote do: x > 5   # conditional
breaks                         # list breakpoints
remove_breaks                  # clear all
continue                       # resume from pry
binding()                      # show current bindings
r Module                       # recompile and reload module
```

---

## Part II: Concurrency and OTP

### 21. Actor Model

Every Elixir process is:
- Isolated — shares no memory with other processes
- Lightweight — ~2KB initial stack; millions fit in memory
- Scheduled cooperatively by the BEAM scheduler (not OS threads)
- Communicating only via message passing

**Why actors vs threads:** no shared state means no race conditions, no deadlocks, no need for mutexes. Process crashes are isolated — a buggy process cannot corrupt another process's state.

---

### 22. Process Primitives

```elixir
pid = spawn(Module, :function, [args])   # create process
pid = spawn(fn -> ... end)               # create with anonymous fn
send(pid, message)                       # send message (non-blocking)

receive do
  pattern1 -> handle1
  pattern2 -> handle2
  after 500 -> handle_timeout            # milliseconds; 0 = poll
end
```

**Persistent process (recursive receive loop):**
```elixir
defmodule Server do
  def loop(state) do
    receive do
      {:get, caller} ->
        send(caller, state)
        loop(state)
      {:set, new_state} ->
        loop(new_state)
    end
  end
end
```

The recursive call `loop(state)` is in tail position — TCO applies, no stack growth.

**Process overhead benchmark:** 1 million sequential spawns ≈ 5 seconds on typical hardware.

**VM process limit:** default ~262,144; increase with `+P 1000000` in VM args (e.g., in `rel/vm.args`).

---

### 23. Links and Monitors

| Feature | `spawn_link` | `spawn_monitor` |
|---------|-------------|----------------|
| Direction | Bidirectional | One-way (monitor → monitored) |
| On crash | Both processes exit (unless trapping) | Monitor receives `{:DOWN, ref, :process, pid, reason}` |
| Atomicity | Atomic with spawn | Atomic with spawn |
| Use case | Parent should die if child dies | Parent should observe but survive child death |

**Trapping exits** converts exit signals to messages:
```elixir
Process.flag(:trap_exit, true)
spawn_link(Module, :func, [])

receive do
  {:EXIT, pid, reason} -> IO.puts "Process #{inspect pid} exited: #{reason}"
end
```

**`Process.monitor/1`** — monitor an already-running process (non-atomic; use `spawn_monitor` for new processes).

---

### 24. Parallel Map Pattern

```elixir
defmodule Parallel do
  def pmap(collection, fun) do
    me = self()
    collection
    |> Enum.map(fn elem ->
      spawn_link(fn -> send(me, {self(), fun.(elem)}) end)
    end)
    |> Enum.map(fn pid ->
      receive do
        {^pid, result} -> result   # ^pid pins to specific sender
      end
    end)
  end
end
```

Pin `^pid` in receive ensures results are matched to their spawning order, preserving collection order despite arbitrary completion order.

---

### 25. Distributed Nodes

**Start named nodes:**
```bash
iex --name node@host --cookie secret_cookie    # long name (FQDN)
iex --sname node --cookie secret_cookie        # short name
```

**Connect and use:**
```elixir
Node.connect(:"node_two@host")      # returns true/false
Node.list()                         # list connected nodes
Node.self()                         # current node name
Node.spawn(:"node_two@host", fn -> ... end)
Node.spawn(:"node_two@host", Module, :func, [args])
```

**Global process registry:**
```elixir
:global.register_name(:my_server, pid)
:global.whereis_name(:my_server)    # returns pid or :undefined
```

**Security:** Cookies are transmitted in plain text. Use network-level security (VPN, TLS) for production distributed systems.

**I/O servers** are PIDs and can be transmitted across nodes — `IO.puts(remote_pid, "message")` writes to the remote node's terminal.

---

### 26. OTP GenServer

GenServer abstracts the receive loop, error handling, and debugging hooks into a behavior.

#### Callbacks

| Callback | When called | Return options |
|----------|-------------|---------------|
| `init/1` | On start | `{:ok, state}`, `{:ok, state, timeout}`, `:ignore`, `{:stop, reason}` |
| `handle_call/3` | `GenServer.call` | `{:reply, result, state}`, `{:noreply, state}`, `{:stop, reason, reply, state}` |
| `handle_cast/2` | `GenServer.cast` | `{:noreply, state}`, `{:stop, reason, state}` |
| `handle_info/2` | Any other message (timeouts, `:DOWN`, etc.) | `{:noreply, state}`, `{:stop, reason, state}` |
| `terminate/2` | Before shutdown | return value ignored |
| `code_change/3` | Hot code upgrade | `{:ok, new_state}` |
| `format_status/2` | `:sys.get_status` | custom status term |

#### Full GenServer Template

```elixir
defmodule MyServer do
  use GenServer

  # ---- Public API ----
  def start_link(initial_state) do
    GenServer.start_link(__MODULE__, initial_state, name: __MODULE__)
  end

  def get_value, do: GenServer.call(__MODULE__, :get)
  def set_value(v), do: GenServer.cast(__MODULE__, {:set, v})

  # ---- Callbacks ----
  @impl true
  def init(state), do: {:ok, state}

  @impl true
  def handle_call(:get, _from, state), do: {:reply, state, state}

  @impl true
  def handle_cast({:set, v}, _state), do: {:noreply, v}

  @impl true
  def handle_info(:timeout, state) do
    # handle process-level timeouts or external messages
    {:noreply, state}
  end

  @impl true
  def terminate(_reason, _state), do: :ok
end
```

#### call vs cast

| | `call` | `cast` |
|-|--------|--------|
| Blocking | Yes — waits for reply | No — fire and forget |
| Return value | Yes | No (`:ok`) |
| Backpressure | Yes — caller blocks if server is slow | No |
| Use for | Reads, synchronous operations | Writes where result is unneeded |

**Default timeout for `call`:** 5000ms. Override: `GenServer.call(pid, msg, timeout_ms)`.

#### Naming

```elixir
GenServer.start_link(__MODULE__, state, name: __MODULE__)   # registered as module atom
GenServer.start_link(__MODULE__, state, name: :my_name)     # arbitrary atom
GenServer.start_link(__MODULE__, state, name: {:global, :my_name})   # global registry
GenServer.start_link(__MODULE__, state, name: {:via, Registry, key}) # Registry
```

#### Debugging

```elixir
GenServer.start_link(__MODULE__, state, debug: [:trace])   # log all messages
:sys.statistics(pid, :get)
:sys.get_status(pid)
:sys.trace(pid, true)
:sys.trace(pid, false)
```

---

### 27. Three-Layer Architecture

The recommended pattern separates concerns into three modules:

```
API Module          — public interface, no state
  ↓ delegates to
Server Module       — GenServer implementation, state management
  ↓ delegates to
Implementation Module — pure functions, business logic, easily tested
```

**Benefits:** The Impl module can be unit-tested without starting the GenServer. The API module can be swapped (e.g., during testing) without changing callers.

---

### 28. OTP Supervision

#### Supervision Strategies

| Strategy | On child crash | When to use |
|----------|---------------|-------------|
| `:one_for_one` | Restart only the crashed child | Children are independent |
| `:one_for_all` | Restart all children | Children are tightly coupled; inconsistency is worse than downtime |
| `:rest_for_one` | Restart crashed child and all children started after it | Children have a startup dependency chain |

#### Worker Restart Options

| Option | Restarted on | When to use |
|--------|-------------|-------------|
| `:permanent` | Any exit | Long-lived services that must always run |
| `:temporary` | Never restarted | One-shot tasks |
| `:transient` | Only abnormal exits (not `:normal`) | Tasks that should succeed or be retried |

```elixir
defmodule MyApp.Application do
  use Application

  def start(_type, _args) do
    children = [
      {MyServer, initial_state},
      {MyWorker, []},
    ]
    Supervisor.start_link(children, strategy: :one_for_one, name: __MODULE__)
  end
end
```

Child spec shorthand: a module implementing `child_spec/1` (GenServer provides this automatically via `use GenServer`).

#### DynamicSupervisor — Runtime Worker Pools

```elixir
defmodule MyApp.WorkerSupervisor do
  use DynamicSupervisor

  def start_link(_opts) do
    DynamicSupervisor.start_link(__MODULE__, :no_args, name: __MODULE__)
  end

  def init(:no_args) do
    DynamicSupervisor.init(strategy: :one_for_one)
  end

  def add_worker(arg) do
    DynamicSupervisor.start_child(__MODULE__, {MyWorker, arg})
  end
end
```

Use when the number of workers is not known at compile time (e.g., one worker per connected user, one worker per job).

---

### 29. Stash Pattern

**Problem:** When a GenServer crashes and is restarted, its init state is the original value — accumulated state is lost.

**Solution:** A separate GenServer ("stash") stores the last-known state. The main server reads from the stash in `init/1` and writes to it in `terminate/2`. The supervisor uses `:rest_for_one` so the stash starts before and outlives the main server.

```elixir
# Supervisor using rest_for_one
children = [
  {MyApp.Stash, initial_value},  # starts first, survives main server crash
  {MyApp.Server, nil},           # reads from Stash in init
]
opts = [strategy: :rest_for_one, name: MyApp.Supervisor]

# Server init reads from stash
def init(_), do: {:ok, MyApp.Stash.get()}

# Server terminate writes to stash
def terminate(_reason, state), do: MyApp.Stash.update(state)
```

---

### 30. Deferred Post-init Work

**Anti-pattern:** Blocking in `init/1`. Supervisors have a timeout for `init`; blocking delays startup and can cause supervisor failures.

**Pattern:** Send yourself a message at the end of init; handle the expensive work in `handle_info`:

```elixir
def init(args) do
  Process.send_after(self(), :kickoff, 0)   # 0ms = as soon as possible
  {:ok, args}
end

def handle_info(:kickoff, state) do
  # do expensive startup work here
  {:noreply, updated_state}
end
```

---

### 31. OTP Applications

An OTP application is a reusable component with a supervision tree.

**mix.exs `application/0`:**
```elixir
def application do
  [
    mod: {MyApp.Application, initial_args},
    registered: [MyApp.Server],      # process names this app registers
    env: [key: default_value],       # application environment
    extra_applications: [:logger],   # standard OTP apps to start
  ]
end
```

**Runtime config:**
```elixir
Application.get_env(:my_app, :key)
Application.get_env(:my_app, :key, default_value)
```

**config/config.exs:**
```elixir
config :my_app, key: value
import_config "#{Mix.env()}.exs"   # environment-specific overrides
```

---

### 32. Hot Code Upgrades

**Requirements:** Distillery (or Mix Releases in Elixir 1.9+), version numbers in `mix.exs`, `.appup` file.

**State migration via `code_change/3`:**
```elixir
@vsn "1"   # state version annotation

def code_change("0", old_state, _extra) do
  new_state = %NewStateShape{field: old_state}
  {:ok, new_state}
end
```

The first argument to `code_change` is the previous `@vsn` string.

**Release workflow:**
```bash
mix release.init
mix release --env=prod
# upgrade:
mix release --env=prod --upgrade
```

---

### 33. Tasks and Agents

#### Task — Concurrent One-Shot Work

```elixir
# Async/await — structured concurrency
task = Task.async(fn -> expensive_computation() end)
other_work()
result = Task.await(task)           # blocks until done (default 5s timeout)
result = Task.await(task, 10_000)   # custom timeout

# Fire and forget (linked to supervisor)
Task.start_link(fn -> send_notification() end)

# Supervised task pool
use Task
def start_link(arg), do: Task.start_link(__MODULE__, :run, [arg])
```

#### Agent — Simple Stateful Process

```elixir
{:ok, pid} = Agent.start_link(fn -> initial_state end)
{:ok, pid} = Agent.start_link(fn -> %{} end, name: __MODULE__)

Agent.get(pid, fn state -> state end)
Agent.update(pid, fn state -> new_state end)
Agent.get_and_update(pid, fn state -> {returned_value, new_state} end)
Agent.stop(pid)
```

#### Task vs Agent vs GenServer

| | Task | Agent | GenServer |
|-|------|-------|-----------|
| Purpose | One-off concurrent work | Simple shared state | Complex server behavior |
| Has state | No | Yes | Yes |
| Has callbacks | No | No | Yes |
| Supervision | Yes | Yes | Yes |
| Blocking | Only await | All ops | Calls only |
| Use when | Parallel computation | Counter, cache, simple KV | Business logic, protocols |

---

### 34. Hungry-Consumer Pattern

**Problem:** Distributing variable-length work to a pool of workers fairly.

**Solution:** Workers ask for work when they're ready rather than receiving work pushed to them. A central dispatcher holds the work queue; idle workers send `:ready` and block; when new work arrives, the dispatcher sends it to the next waiting worker.

```
[Work Queue] ←push— [Producer]
      ↓
  [Dispatcher] ←:ready— [Worker 1]
                ←:ready— [Worker 2]
                ←:ready— [Worker 3]
```

This naturally handles backpressure: if all workers are busy, the dispatcher queues `:ready` messages.

---

## Part III: Metaprogramming and Advanced Features

### 35. Macros

**Core rule:** Never use a macro when a function suffices. Macros add complexity; functions are easier to compose, test, and reason about.

**When macros are appropriate:**
- Extending the language syntax
- `use` hooks that inject code into modules
- DSLs where compile-time code generation is necessary
- Avoiding repetitive boilerplate that functions cannot eliminate

#### AST Representation

Every Elixir expression has an internal representation (the AST):
- Atoms, numbers, lists, and 2-tuples represent themselves
- Everything else: `{function_name_or_atom, metadata_keyword_list, args_list}`

```elixir
quote do: 1 + 2
# => {:+, [context: Elixir, import: Kernel], [1, 2]}

quote do: if true, do: 1
# => {:if, [...], [true, [do: 1]]}
```

#### defmacro

```elixir
defmodule My do
  defmacro my_if(condition, clauses) do
    do_clause   = Keyword.get(clauses, :do, nil)
    else_clause = Keyword.get(clauses, :else, nil)
    quote do
      case unquote(condition) do
        val when val in [false, nil] -> unquote(else_clause)
        _                            -> unquote(do_clause)
      end
    end
  end
end
```

- `defmacro` parameters receive **unevaluated AST**, not values
- `quote do: ...` produces the AST for the enclosed code
- `unquote(expr)` injects a value or AST fragment into a quote block
- `unquote_splicing(list)` splices a list of AST fragments

#### Macro Hygiene

Variables defined inside a macro body do not leak into the caller's scope. This prevents naming collisions.

**Breaking hygiene deliberately:**
```elixir
quote do
  var!(x) = 10   # x in caller's scope is now 10
end
```

Use `bind_quoted:` to defer evaluation and prevent double-evaluation of args:
```elixir
quote bind_quoted: [name: name] do
  def unquote(name)(), do: unquote(name)
end
```

#### Useful Macro Introspection Functions

```elixir
Code.eval_quoted(ast)
Code.eval_string("1 + 2")
Code.string_to_quoted("1 + 2")
Macro.to_string(ast)           # AST back to source
Macro.expand(ast, __ENV__)
```

#### Operator Overriding

```elixir
defmodule MyMath do
  import Kernel, except: [+: 2]
  defmacro a + b do
    quote do: Matrix.add(unquote(a), unquote(b))
  end
end
```

**Require:** If using macros from another module, `require` that module before the first macro call.

---

### 36. Behaviours

Behaviours define a mandatory interface that implementing modules must satisfy. The compiler warns when callbacks are missing.

```elixir
# Define behaviour
defmodule Parser do
  @callback parse(String.t()) :: {:ok, term} | {:error, String.t()}
  @callback extensions() :: [String.t()]
end

# Implement behaviour
defmodule JSONParser do
  @behaviour Parser

  @impl Parser
  def parse(str), do: Jason.decode(str)

  @impl Parser
  def extensions, do: [".json"]
end
```

`@impl ModuleName` annotation causes the compiler to verify the function matches a declared callback — prevents typos in callback names.

**Behaviours vs Protocols:** Behaviours dispatch at compile time via module selection; protocols dispatch at runtime via the type of the first argument.

---

### 37. `use` and `__using__`

`use Module` calls `Module.__using__/1` as a macro in the calling module's context. This injects code.

```elixir
defmodule Logging do
  defmacro __using__(_opts) do
    quote do
      require Logger
      def log(msg), do: Logger.info("[#{__MODULE__}] #{msg}")
      defoverridable [log: 1]   # caller can override
    end
  end
end

defmodule MyServer do
  use Logging   # injects log/1 and require Logger
end
```

`defoverridable` marks injected functions as overridable with `defoverride`.

---

### 38. Protocols

Protocols enable polymorphic dispatch based on the runtime type of a value.

```elixir
defprotocol Drawable do
  def draw(shape)
end

defimpl Drawable, for: Circle do
  def draw(circle), do: "Drawing circle r=#{circle.radius}"
end

defimpl Drawable, for: Rectangle do
  def draw(rect), do: "Drawing #{rect.w}x#{rect.h} rect"
end

defimpl Drawable, for: Any do   # requires @fallback_to_any true
  def draw(_), do: "Drawing unknown shape"
end
```

**`@fallback_to_any true`** in the protocol definition enables the `Any` fallback.

**Types protocols dispatch on:** `Atom`, `BitString`, `Float`, `Function`, `Integer`, `List`, `Map`, `PID`, `Port`, `Reference`, `Tuple`, any struct by module name, `Any`

#### Built-in Protocols

| Protocol | Key function(s) | Used by |
|----------|----------------|---------|
| `Enumerable` | `count/1`, `member?/2`, `reduce/3`, `slice/1` | `Enum`, `Stream` |
| `Collectable` | `into/1` | comprehensions, `Enum.into/2` |
| `Inspect` | `inspect/2` | `IO.inspect`, `inspect/1` |
| `String.Chars` | `to_string/1` | string interpolation `#{}` |
| `List.Chars` | `to_charlist/1` | charlist operations |

#### Enumerable.reduce/3 Contract

The reduce function receives an accumulator wrapped in a command tuple:
- `{:cont, acc}` — continue, process next element
- `{:halt, acc}` — stop, return `{:halted, acc}`
- `{:suspend, acc}` — pause, return `{:suspended, acc, continuation}` where `continuation` is a function to resume

This contract enables lazy evaluation, early termination, and interleaving of streams.

---

### 39. Custom Sigils

```elixir
defmodule LineSigil do
  @doc "~l splits on newlines"
  def sigil_l(lines, _opts) do
    lines |> String.trim_trailing() |> String.split("\n")
  end

  @doc "~L splits on newlines, no interpolation"
  def sigil_L(lines, _opts) do
    lines |> String.trim_trailing() |> String.split("\n")
  end
end

# Usage:
import LineSigil
~l"""
line 1
line 2
"""
# => ["line 1", "line 2"]
```

**Convention:** lowercase sigil name = string interpolation supported; uppercase = no interpolation.

---

### 40. Umbrella Projects

An umbrella project groups multiple OTP applications that are developed and versioned together.

```bash
mix new my_system --umbrella
cd my_system
mix new apps/core
mix new apps/web --sup
mix new apps/worker --sup
```

**Structure:**
```
my_system/
  mix.exs              # umbrella root (no lib/, just apps/)
  apps/
    core/
      mix.exs
      lib/
    web/
      mix.exs
      lib/
```

**Inter-app dependency in apps/web/mix.exs:**
```elixir
defp deps do
  [{:core, in_umbrella: true}]
end
```

**Trade-offs:**
- Pro: single `mix test` runs all apps; shared configuration; easy cross-app refactoring
- Con: all apps must be compatible with the same OTP/Elixir version; harder to deploy subsets independently
- Use when apps are always deployed together and share a development lifecycle

---

### 41. Exceptions

**Raising exceptions:**
```elixir
raise RuntimeError, message: "something went wrong"
raise "shorthand for RuntimeError"
raise MyError, field: value
```

**Handling exceptions:**
```elixir
try do
  risky_operation()
rescue
  RuntimeError -> handle_runtime()
  e in [ArgumentError, FunctionClauseError] -> handle(e)
  e -> reraise e, __STACKTRACE__   # re-raise preserving stacktrace
catch
  :exit, reason -> handle_exit(reason)
  :throw, value -> handle_throw(value)
  :error, reason -> handle_error(reason)
after
  cleanup()   # always runs, return value ignored
else
  result -> handle_no_exception(result)   # runs if no exception
end
```

**`rescue` vs `catch`:**
- `rescue` handles Elixir exceptions (structs implementing `Exception` behaviour)
- `catch` handles Erlang-style exits and throws

**Custom exceptions:**
```elixir
defmodule MyError do
  defexception message: "default message", code: nil

  @impl true
  def exception(opts) do
    %MyError{message: opts[:message] || "default", code: opts[:code]}
  end
end

raise MyError, message: "custom", code: 404
```

**Elixir philosophy:** Let processes crash. Use supervisors to restart them. Reserve exceptions for truly exceptional conditions, not for expected error paths. Prefer `{:ok, value}` / `{:error, reason}` tuples.

---

### 42. Type Specifications

Type specs are for tools (Dialyzer, documentation generation), not runtime enforcement.

#### Syntax

```elixir
@spec function_name(param_type, param_type) :: return_type
@spec function_name(param_type) :: return_type when param_type: constraint

@type my_type :: integer | atom
@typep private_type :: {atom, integer}   # private to module
@opaque opaque_type :: term              # external modules see only the name
```

#### Type Reference

| Type | Meaning |
|------|---------|
| `any` / `term` | Any Elixir value |
| `none` / `no_return` | No value (diverges or raises) |
| `atom` | Any atom |
| `boolean` | `true | false` |
| `integer` | Any integer |
| `float` | Any float |
| `number` | `integer | float` |
| `binary` | Any binary |
| `bitstring` | Any bitstring |
| `list(t)` | List of `t` |
| `[t]` | List of `t` |
| `nonempty_list(t)` | Non-empty list |
| `keyword(t)` | Keyword list with values of type `t` |
| `{t1, t2}` | 2-tuple |
| `%{key: type}` | Map with specific shape |
| `%Module{}` | Struct |
| `t1 | t2` | Union |
| `(t1, t2 -> t3)` | Function type |
| `pid` | Process ID |
| `port` | Port |
| `reference` | Reference |
| `non_neg_integer` | `>= 0` |
| `pos_integer` | `> 0` |
| `neg_integer` | `< 0` |
| `as_boolean(t)` | `t`, but treated as truthy/falsy |

#### Dialyzer Usage

```bash
mix dialyzer       # requires dialyxir in deps
```

Dialyzer performs success typing — it finds code paths that will definitely fail, without requiring complete type annotations. Incremental: builds a PLT (Persistent Lookup Table) of known types.

```elixir
# deps in mix.exs:
{:dialyxir, "~> 1.0", only: [:dev], runtime: false}
```

---

## Appendix: Anti-Patterns Reference

### Language Level

| Anti-pattern | Problem | Correct approach |
|-------------|---------|-----------------|
| `String.to_atom/1` on untrusted input | Atom table never GC'd; DoS | `String.to_existing_atom/1` |
| Single-quoted strings as strings | Charlist, not binary | Use double-quoted strings |
| `Enum` on large/infinite sequences | Creates intermediate lists | Use `Stream` |
| Non-tail-recursive recursion on large lists | Stack overflow | Use accumulator pattern |
| Functions expecting atom keys getting string keys | `%{"key" => val}` ≠ `%{key: val}` | Normalize at boundaries with `Map.new/2` or pattern on both |
| Missing `^` when intending to match existing variable | Rebinds instead of matches | Pin with `^variable` |

### Concurrency Level

| Anti-pattern | Problem | Correct approach |
|-------------|---------|-----------------|
| Exceptions for control flow | Performance cost, unclear intent | Return `{:ok, _}` / `{:error, _}` tuples |
| Blocking in `GenServer.init/1` | Delays supervisor startup; risks timeout | Use `Process.send_after(self(), :kickoff, 0)` |
| `GenServer.call` with default timeout on slow operations | 5s timeout crashes caller | Pass explicit timeout or use `cast` |
| Mutable global state / ETS as primary state | Bypasses supervision model | Keep state in supervised GenServers |
| `spawn` without links/monitors | Orphaned processes on crash | Use `spawn_link` or `spawn_monitor` |
| Sending large messages between processes | Copying cost; GC pressure | Pass references/PIDs; keep state in owning process |
| Unregistered processes in distributed system | Brittle PID-based addressing | Use `:global`, `Registry`, or `gproc` |

### OTP Level

| Anti-pattern | Problem | Correct approach |
|-------------|---------|-----------------|
| All children under `:one_for_all` | One crash restarts everything | Use `:one_for_one` unless tight coupling requires otherwise |
| `:permanent` workers for one-shot tasks | Infinite restart loop | Use `:temporary` |
| Catching all errors in GenServer | Hides bugs; supervisor can't fix what it doesn't know about | Let it crash; supervisor will restart |
| Storing process state outside the GenServer | State lives in process mailbox or heap; external storage is complex | Keep state in `state` argument of callbacks |

### Macro Level

| Anti-pattern | Problem | Correct approach |
|-------------|---------|-----------------|
| Using macros where functions suffice | Hard to test, debug, compose | Write a function |
| Double-evaluating macro arguments | Side effects run twice | Use `bind_quoted:` |
| Breaking hygiene unnecessarily | Name collisions in caller scope | Use `var!` only when required |
| Forgetting `require` before macro use | Compilation error | Add `require ModuleName` before first use |

---

## Appendix: Quick-Reference Decision Trees

### Should I use a function or a macro?

1. Does the caller need unevaluated code (AST)? → Macro
2. Does this define syntax that doesn't fit function call form? → Macro
3. Does `use` need to inject code into a module? → Macro
4. Otherwise → Function

### How should I handle errors?

1. Expected failure path (network down, validation failed, not found)? → `{:ok, _}` / `{:error, _}` tuples, `with`
2. Truly unexpected condition (programmer error, impossible state)? → `raise`, let the process crash
3. External Erlang library throws? → `catch :throw, value`
4. Process must survive child crashes? → `spawn_monitor` or `Process.flag(:trap_exit, true)`

### Which collection type?

1. Fixed-size, positional, heterogeneous? → Tuple `{a, b, c}`
2. Ordered sequence, functional processing? → List `[1, 2, 3]`
3. Named fields, compile-time shape? → Struct `%MyStruct{}`
4. General key-value, any key type? → Map `%{}`
5. Options to a function, ordered/duplicate-key? → Keyword list `[key: val]`
6. Large/infinite sequence, memory matters? → Stream

### Supervision strategy?

1. Children are independent? → `:one_for_one`
2. Children are tightly coupled (inconsistent state is worse than downtime)? → `:one_for_all`
3. Later children depend on earlier children? → `:rest_for_one`
4. Number of children not known at compile time? → `DynamicSupervisor`

---

## Appendix: Core BEAM/OTP Architecture Notes

**BEAM scheduler:** One OS thread per logical CPU core. Each runs a reduction-based scheduler. Processes yield after ~2000 reductions (function calls). No cooperative yields required; IO and certain BIFs preempt automatically.

**Garbage collection:** Per-process. Each process has its own heap; GC does not stop other processes. Short-lived processes (Tasks) produce minimal GC pressure.

**ETS (Erlang Term Storage):** Shared in-memory tables, outside the process heap. Not subject to process GC. Survives process restarts if created by a supervisor. Suitable for caches and lookup tables. Concurrent reads; configurable write concurrency. Not replicated across nodes (use Mnesia for that).

**Hot code loading:** BEAM keeps two versions of a module in memory simultaneously (current + old). Processes using old code continue running; new processes and fully-qualified calls use new code. After two loads, old code is purged and any processes still using it are killed.

**Distribution:** Nodes communicate via TCP with Erlang's distribution protocol. All inter-node messages are serialized/deserialized automatically. Latency is non-zero; design for asynchronous patterns.

**Process dictionary:** `Process.put/2`, `Process.get/1` — mutable per-process key-value store. Available but discouraged; breaks functional reasoning. Legitimate uses: storing context for Logger metadata.
