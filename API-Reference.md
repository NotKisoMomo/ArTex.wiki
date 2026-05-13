# API Reference

---

## Configuration

### `ArTex.configure(opts)`

Must be called before any other ArTex method. Can only be called once.

| Field | Type | Required | Description |
|---|---|---|---|
| `NetworkManager` | `table` | ✓ | Server-side network facilitator |
| `NetworkController` | `table` | ✓ | Client-side network facilitator |
| `ContextStructure` | `table` | ✓ | Folder structure definition |
| `Manifest` | `table?` | -- | Injected as `ctx.Manifest` |
| `Verbosity` | `string?` | -- | `"trace"` \| `"warn"` \| `"error"` \| `"silent"` |
| `Timeout` | `number?` | -- | Seconds before a phase is considered hung. Default `30` |
| `Strict` | `boolean?` | -- | Turn soft warnings into hard errors |
| `TierOrder` | `{ string }?` | -- | Custom tier boot order |

### `ArTex.Inside(context, namespace, name, value)`

Manually inject a value into ctx before compile. Locked once `compile()` starts.

```lua
ArTex.Inside("Server", "Packages", "Keep", Keep)   -- ctx.Packages.Keep on server
ArTex.Inside("Shared", "Packages", "Fabrik", F)    -- ctx.Packages.Fabrik on both
ArTex.Inside(nil, nil, "GameVersion", "1.0.0")     -- ctx.GameVersion on both
```

### `ArTex.priority(map)`

Define boot order for entire tiers. Call after all `Inside()` calls and before `compile()`.

```lua
ArTex.priority({
    Services    = { "DataService", "PlayerService" },
    Managers    = { "NetworkManager", "CombatManager" },
    Controllers = { "NetworkController", "HUDController" },
})
```

### `ArTex.compile(opts?) -> Promise`

Scans folders, resolves order, runs lifecycle, returns a promise.

```lua
ArTex.compile({ dry = true })  -- prints boot order without running lifecycle

ArTex.compile():next(function()
    print("boot complete")
end):catch(warn)
```

### `ArTex.reconfigure(opts)`

Update non-structural configure options at runtime.

---

## Boot Control

### `ArTex.gate(name, fn)`

Declare a named condition that must return true before a module with `Gate = name` is allowed to start.

```lua
ArTex.gate("DataReady", function()
    return ArTex.Cache.has("GlobalSettings")
end)
```

### `ArTex.precompile(fn)`

Runs synchronously before scanning begins.

### `ArTex.postcompile(fn)`

Alias for `defer` -- runs after all modules have started.

### `ArTex.compiled(fn)`

Fires once all modules have started. Injects a full built ctx.

```lua
ArTex.compiled(function(ctx)
    local PS = ctx.GetService("PlayerService")
end)
```

### `ArTex.loaded(fn)`

Fires once all modules have started. Receives the raw module list.

### `ArTex.disable(name)` / `ArTex.enable(name)`

Programmatically disable or re-enable a module before compile.

### `ArTex.replace(name, module)`

Swap a module before compile.

### `ArTex.freeze()`

Lock ctx after compile -- no further mutations.

### `ArTex.seal()`

Lock ArTex itself -- no further configure or install calls.

### `ArTex.reset()`

Full teardown to pre-configure state. Studio only.

### `ArTex.isReady() -> boolean`

Returns true after compile completes.

### `ArTex.uptime() -> number`

Seconds since compile completed.

### `ArTex.phase() -> string`

Current phase name during compile.

---

## Module Access

### `ArTex.get(name) -> table`

Synchronous lookup. Errors if module not found or compile hasn't reached it yet.

### `ArTex.has(name) -> boolean`

Returns true if a module with that name is registered.

### `ArTex.resolve(name) -> table`

Synchronously yields the calling thread until the named module is started, then returns it. Must be called inside a coroutine -- safe inside `Start`.

```lua
function PlayerService.Start(ctx)
    _Network = ctx.ArTex.resolve("NetworkManager")
end
```

### `ArTex.await(name) -> Promise`

Returns a promise that resolves when the named module finishes `Start`.

### `ArTex.status(name) -> string`

Returns `"pending"` \| `"warmup"` \| `"init"` \| `"starting"` \| `"started"` \| `"errored"` \| `"skipped"` \| `"destroyed"`.

### `ArTex.context() -> string`

Returns `"Server"` or `"Client"`.

### `ArTex.modules() -> { ModuleInfo }`

Returns all registered modules with status, tier, timing, tags, version, alias.

---

## Registry

```lua
ArTex.getTagged(tag)              -- all modules with matching tag
ArTex.getTier(name)               -- tier string for named module
ArTex.getContext(name)            -- context string for named module
ArTex.tag(name, tags)             -- add tags to a module post-registration
ArTex.untag(name, tags)           -- remove tags
ArTex.schema(name)                -- Schema channels declared by a module
ArTex.exports(name)               -- Exports whitelist of a module
ArTex.find(fn)                    -- first module matching predicate
ArTex.filter(fn)                  -- all modules matching predicate
ArTex.search(query)               -- search names, tags, aliases
```

---

## Events

```lua
ArTex.loaded(fn)                  -- all modules started, receives module list
ArTex.compiled(fn)                -- all modules started, receives ctx
ArTex.onError(fn)                 -- fires on any module error
ArTex.onModuleLoaded(fn)          -- fires per module as each starts
ArTex.onPhaseStart(phase, fn)     -- fires before a phase begins globally
ArTex.onPhaseEnd(phase, fn)       -- fires after a phase completes globally
ArTex.onProgress(fn)              -- fires during compile with percent complete
```

---

## Middleware

```lua
-- global -- fires for every module every phase
ArTex.middleware(function(ctx, next)
    local t = os.clock()
    next()
    local ms = (os.clock() - t) * 1000
    if ms > 50 then warn(ctx.module, "slow:", ms) end
end)

-- phase-specific
ArTex.middleware("start", function(ctx, next)
    next()
end)
```

Middleware ctx fields: `module`, `phase`, `tier`, `context`, `time`.

---

## Plugin System

```lua
ArTex.install(plugin, opts?) -> PluginHandle
ArTex.open(pluginName, methodName, ...)
ArTex.plug(pluginName) -> PluginHandle?
ArTex.extend(name, methods)
```

---

## Async Utilities

```lua
ArTex.promise(fn)             -- Fabrik.promise
ArTex.race(promises)          -- Fabrik.promise.race
ArTex.timeout(promise, secs)  -- Fabrik.promise.timeout
ArTex.signal()                -- Fabrik.signal.new()
ArTex.atom(value)             -- Fabrik.atom
ArTex.molecule(shape)         -- Fabrik.molecule
ArTex.batch(fn)               -- Fabrik.batch
ArTex.latch()                 -- Fabrik.latch.new()
ArTex.interval(secs, fn)      -- Fabrik.thread.interval
ArTex.debounce(fn, secs)
ArTex.throttle(fn, secs)
ArTex.measure(fn)             -- returns elapsed milliseconds
ArTex.defer(fn)               -- runs after compile settles
```

---

## Schema Utilities

```lua
ArTex.channel(name, shape, opts)
ArTex.define(name, shape, opts)
ArTex.post(name, ...)
ArTex.subscribe(name, fn)
ArTex.party(name)
ArTex.validate(name, data)
ArTex.route(name, shape, opts)
ArTex.Type                        -- Schema.Type factory shorthand
```

---

## Reactive Utilities

```lua
ArTex.useState(key, initial)
ArTex.useAtom(initial)
ArTex.useMolecule(shape)
ArTex.bind(key, instance, property)
ArTex.unbind(key)
ArTex.stream(cacheKey, player?)   -- push cache key to client(s) over unreliable
```

---

## Store

Redux-style reducer pattern on top of Cache.

```lua
local RoundStore = ArTex.store("Round", {
    state = "lobby",
    time  = 0,
}, {
    StartRound = function(state, data)
        return { state = "active", time = data.duration }
    end,
    EndRound = function(state)
        return { state = "lobby", time = 0 }
    end,
})

RoundStore.dispatch("StartRound", { duration = 120 })
RoundStore.getState()
RoundStore.subscribe(function(new, old) end)
RoundStore.reset()
```

---

## Feature Flags

```lua
ArTex.setFlag(name, value)
ArTex.flag(name) -> boolean
ArTex.flags                       -- all active flags table
```

Modules declare required flags:
```lua
MyModule.Flags = { "NewCombatSystem" }
-- module only boots if all listed flags are true
```

---

## Gates

```lua
ArTex.gate(name, fn)              -- register a named gate condition
```

Modules declare a gate:
```lua
MyModule.Gate = "DataReady"
-- waits for ArTex.gate("DataReady", fn) to return true before starting
```

---

## Reactive Conditions

```lua
-- fires when all flags are true
ArTex.when({ "FlagA", "FlagB" }, function()
    print("both flags enabled")
end)

-- fires when cache key equals expected value, reactive
ArTex.when({ Cache = "RoundState", is = "combat" }, function()
    print("combat started")
end)
```

---

## Commands and Queries

```lua
ArTex.command(name, fn)
ArTex.query(name, fn)
ArTex.dispatch(name, data) -> Promise
ArTex.ask(name, data)      -> Promise
```

---

## Workflows

```lua
ArTex.workflow(name, steps)
ArTex.runWorkflow(name, data) -> Promise
ArTex.cancelWorkflow(id)
ArTex.workflowStatus(id)
```

---

## Global Events

```lua
ArTex.event(name)
ArTex.emit(name, data)
ArTex.on(name, fn)
ArTex.off(name, fn)
```

---

## Scheduling

```lua
ArTex.schedule(interval, fn) -> id
ArTex.cancelSchedule(id)
```

---

## Metrics

```lua
ArTex.metric(name, type)          -- "counter" | "gauge" | "histogram"
ArTex.increment(name, amount?)
ArTex.gauge(name, value)
ArTex.histogram(name, value)
```

---

## Diagnostics

```lua
ArTex.report()                    -- flat timing table
ArTex.trace()                     -- full ordered event log
ArTex.health()                    -- live health of every module
ArTex.inspect(name)               -- full metadata for a module
ArTex.compare(nameA, nameB)       -- side-by-side metadata diff
ArTex.snapshot()                  -- point-in-time state capture
ArTex.diff(snap1, snap2)          -- what changed between two snapshots
ArTex.why(name)                   -- explain a module's current status
ArTex.span(name)                  -- open a named profiler span
ArTex.endSpan(name)               -- close a span
ArTex.checkpoint(name)            -- named snapshot during compile
ArTex.rollback(name)              -- revert to named checkpoint
ArTex.diagnostics                 -- bootTime, moduleCount, errorCount, byTier...
```

---

## Logging

```lua
ArTex.log(level, message)
ArTex.print(message)
ArTex.warn(message)
ArTex.error(message)
ArTex.assert(condition, message)
ArTex.protect(fn)

-- scoped to module, respects Verbosity
ctx.Log.trace(message)
ctx.Log.info(message)
ctx.Log.warn(message)
ctx.Log.error(message)
```

---

## Testing

```lua
ArTex.mock(name, mockModule)
ArTex.isMocked(name)
ArTex.pin(name)
ArTex.unpin(name)
ArTex.spy(name, method)
ArTex.benchmark(name)
ArTex.expect(value)
ArTex.scenario(name, opts) -> Scenario
ArTex.why(name)
```
