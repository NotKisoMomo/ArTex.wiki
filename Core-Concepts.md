# Core Concepts

---

## Architecture

ArTex organises your codebase into tiers that boot in strict order:

```
Shared  ->  Services  ->  Managers  ->  Controllers
```

Every tier fully completes all three lifecycle phases before the next tier begins. Within a tier, `ArTex.priority()` controls order. Modules at the same priority level run concurrently.

---

## Tiers

| Tier | Lives in | Purpose |
|---|---|---|
| `Shared` | `ReplicatedStorage` | Packages, utilities, constants -- available on both sides |
| `Services` | `ServerStorage` | Core game logic -- player data, combat, economy |
| `Managers` | `ServerStorage` | Orchestrators -- networking, notifications, sessions |
| `Controllers` | `ReplicatedStorage/Client` | Client-side logic -- HUD, input, character |

Tier names come directly from your `ContextStructure`. You can rename or add tiers freely -- ArTex infers everything from the folder structure you declare.

---

## Lifecycle

Every module runs through three phases in strict tier order:

```
── Tier: Shared ──────────────────────────────
   Warmup()    synchronous, no ctx, constants and upvalues only
   Init(ctx)   ctx available, set up signals, atoms, internal state
   Start(ctx)  world live, connect events, call other modules

── Tier: Services ────────────────────────────
   Warmup -> Init -> Start

── Tier: Managers ────────────────────────────
   Warmup -> Init -> Start

── Tier: Controllers ─────────────────────────
   Warmup -> Init -> Start
```

Each phase is latch-gated -- every module in a tier must complete a phase before any module in that tier advances. This guarantees that when `Start` runs, every peer module's `Init` has already finished.

### Phase Rules

| Phase | ctx | World | Use for |
|---|---|---|---|
| `Warmup` | ✗ | ✗ | Constants, upvalues, module-level tables |
| `Init` | ✓ | ✗ | Signals, atoms, latches, internal state |
| `Start` | ✓ | ✓ | Event connections, peer module calls, reactions |
| `Cleanup` | -- | -- | Custom teardown before ArTex disconnects |

---

## Module Shape

A module is any ModuleScript that returns a table. All fields are optional -- ArTex infers `tier` and `context` from the folder it lives in.

```lua
local PlayerService = {}

PlayerService.Context      = "Server"   -- override folder detection
PlayerService.Alias        = "PS"       -- ArTex.get("PS") works
PlayerService.Tags         = { "Core" } -- ArTex.getTagged("Core")
PlayerService.After        = { "DataService" } -- soft ordering within tier
PlayerService.Critical     = false      -- true = error halts entire compile
PlayerService.Optional     = false      -- true = errors are silently swallowed
PlayerService.Retry        = 0          -- auto-retry Start up to N times
PlayerService.Timeout      = 30         -- per-module timeout override
PlayerService.Verbosity    = "warn"     -- per-module log level override
PlayerService.Exports      = { "GetProfile" } -- Guard plugin whitelist
PlayerService.Flags        = { "NewSystem" }  -- only boots if all flags true
PlayerService.Gate         = "DataReady"      -- waits for named gate to pass
PlayerService.Boot         = true       -- Shared modules: opt-in to lifecycle

function PlayerService.Warmup() end
function PlayerService.Init(ctx) end
function PlayerService.Start(ctx) end
function PlayerService.Cleanup() end

return PlayerService
```

---

## Context -- ctx

Every `Init` and `Start` receives a fully-assembled `ctx` table. No `require` calls inside modules. No global state.

```lua
function PlayerService.Start(ctx)
    ctx.ArTex             -- ArTex itself
    ctx.Cache             -- built-in reactive cache
    ctx.Context           -- "Server" | "Client"
    ctx.Net               -- NetworkManager on server, NetworkController on client
    ctx.Log               -- scoped logger respecting this module's Verbosity
    ctx.Module            -- this module's own table
    ctx.Name              -- "PlayerService"
    ctx.Tier              -- "Services"
    ctx.Manifest          -- from configure()
    ctx.Player            -- LocalPlayer on client, nil on server
    ctx.NetworkManager    -- server network facilitator
    ctx.NetworkController -- client network facilitator

    -- namespaced from ContextStructure
    ctx.Services.DataService
    ctx.Managers.NetworkManager
    ctx.Packages.Keep

    -- generated GetX helpers
    ctx.GetService("DataService")
    ctx.GetManager("NetworkManager")
    ctx.GetPackage("Keep")
    ctx.GetController("HUDController")

    -- dot-path shorthand
    ctx.use("Packages.Keep")
    ctx.use("Services.DataService")
end
```

### GetX Helpers

ArTex generates a `GetX` function on ctx for every tier in your `ContextStructure`. All of them error if the module is not found -- never silently return nil.

```lua
ctx.GetService("PlayerService")      -- errors if not found
ctx.GetManager("NetworkManager")
ctx.GetController("HUDController")
ctx.GetPackage("Keep")
ctx.GetUtility("Promise")
```

---

## Dependency Injection

### `ctx.use(path)`

Resolves a dot-path on ctx synchronously. Safe inside `Init` and `Start`.

```lua
function PlayerService.Init(ctx)
    _Keep = ctx.use("Packages.Keep")
    _Lib  = ctx.use("Utility.Lib")
end
```

### `ArTex.resolve(name)`

Synchronously yields the current thread until the named module is started, then returns it directly. Safe inside `Start` -- runs in a spawned coroutine.

```lua
function PlayerService.Start(ctx)
    _Network = ctx.ArTex.resolve("NetworkManager")
    -- resumes here once NetworkManager.status == "started"
    _Network.Post(...)
end
```

### `ArTex.await(name)`

Async version -- returns a Fabrik promise that resolves when the named module finishes `Start`.

```lua
function PlayerService.Start(ctx)
    ctx.ArTex.await("DataService"):next(function(DataService)
        DataService.GetData(player)
    end)
end
```

---

## Priority System

Define boot order for entire tiers in one place. Position in the array is the priority. Modules not listed fall to the end in scan order.

```lua
ArTex.priority({
    Services = {
        "DataService",     -- 1st
        "PlayerService",   -- 2nd
        "CombatService",   -- 3rd
    },
    Managers = {
        "NetworkManager",
        "CombatManager",
    },
    Controllers = {
        "NetworkController",
        "HUDController",
        "CharacterController",
    },
})
```

Priority resolution order:
1. `ArTex.priority()` map
2. `Module.BootPriority` -- overrides the map for that module
3. `Module.After` -- soft ordering within the same priority level
4. Folder scan order -- final fallback

---

## Reactive Cache

ArTex ships a built-in key-value cache on `ctx.Cache` and `ArTex.Cache`. Every write fires watchers. Computed keys recompute when dependencies change. TTL keys auto-expire.

```lua
-- write and read
ctx.Cache.set("RoundState", "lobby")
ctx.Cache.get("RoundState")

-- watch for changes
ctx.Cache.watch("RoundState", function(new, old)
    print("state:", old, "->", new)
end)

-- derived value
ctx.Cache.computed("IsInCombat", function()
    return ctx.Cache.get("RoundState") == "combat"
end, { "RoundState" })

-- TTL
ctx.Cache.ttl("SessionToken", "abc123", 300)

-- atomic update
ctx.Cache.atomic("PlayerHP", function(current)
    return math.max(0, current - 25)
end)

-- namespaced view
local PlayerCache = ctx.Cache.namespace("Player")
PlayerCache.set("123.HP", 100)
```

---

## Networking

ArTex does not ship a NetworkManager or NetworkController -- you provide them via `configure()`. ArTex injects them into every module as `ctx.Net`, resolving to the correct side automatically.

```lua
-- server
ctx.Net  -- your NetworkManager
-- client
ctx.Net  -- your NetworkController
```

See [Patterns](Patterns) for a full NetworkManager and NetworkController implementation.

---

## Client Table

Services can optionally expose methods directly to clients without manually wiring Schema channels. Declare a `Client` table -- ArTex auto-registers invoke channels and generates a transparent proxy on the client.

```lua
-- server
PlayerService.Client = {
    GetProfile = function(self, player)
        return PlayerService.GetProfile(player)
    end,
    PurchaseItem = {
        rate    = 1,
        per     = 5,
        handler = function(self, player, itemId)
            return ShopService.Purchase(player, itemId)
        end,
    },
}
```

```lua
-- client -- proxy injected automatically, calls go over invoke
local PlayerService = ctx.GetService("PlayerService")

PlayerService.GetProfile():next(function(profile)
    print(profile.Archive.Level)
end)
```

---

## Cycle Detection

ArTex runs a dependency graph scan before boot. If a cycle is found in `After` declarations, compile errors immediately with a clear message:

```
[ArTex] ✗ Dependency cycle detected before boot
  CombatManager → PlayerService → DataService → CombatManager ← cycle
  Fix: remove 'CombatManager' from 'DataService.After'
       or use ArTex.await() inside Start instead
```

---

## compiled and loaded

```lua
-- fires once all modules have started -- raw module list
ArTex.loaded(function(modules)
    print(#modules, "modules booted")
end)

-- fires once all modules have started -- full ctx injected
ArTex.compiled(function(ctx)
    local PlayerService = ctx.GetService("PlayerService")
    PlayerService.PlayerAdded(function(player)
        print(player.Name, "joined")
    end)
end)
```
