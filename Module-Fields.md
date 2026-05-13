# Module Fields

All fields on a module are optional. ArTex infers `tier` and `context` from the folder the module lives in.

---

## Identity

| Field | Type | Description |
|---|---|---|
| `Context` | `string?` | `"Server"` \| `"Client"` \| `"Shared"` -- overrides folder detection |
| `Alias` | `string?` | Short name -- `ArTex.get("Alias")` works as shorthand |
| `Version` | `string?` | Semver string -- shown in Inspector and Docs plugin |
| `Description` | `string?` | Shown in Inspector and Docs plugin |
| `Tags` | `{ string }?` | Used with `ArTex.getTagged()` |

---

## Boot Control

| Field | Type | Default | Description |
|---|---|---|---|
| `NoBoot` | `boolean?` | `false` | Skip entirely -- never started by ArTex |
| `Boot` | `boolean?` | `false` | Shared modules only -- opt-in to lifecycle |
| `BootPriority` | `number?` | nil | Overrides the priority map for this module |
| `After` | `{ string }?` | nil | Soft ordering -- boots after listed modules within the same tier |
| `Optional` | `boolean?` | `false` | Errors are silently swallowed regardless of Verbosity |
| `Critical` | `boolean?` | `false` | Any error immediately halts the entire compile |
| `Retry` | `number?` | `0` | Auto-retry Start up to N times before erroring |
| `MaxRestarts` | `number?` | `3` | Watchdog plugin restart limit |
| `Timeout` | `number?` | global | Per-module timeout, overrides global configure value |
| `Singleton` | `boolean?` | `true` | Set false to allow multiple instances |
| `Verbosity` | `string?` | global | Per-module log level, overrides global |
| `Flags` | `{ string }?` | nil | Module only boots if all listed flags are true |
| `Gate` | `string?` | nil | Waits for named gate to pass before starting |

---

## Declarations

| Field | Type | Description |
|---|---|---|
| `Schema` | `table?` | Inline Schema channel definitions -- auto-registered on boot |
| `Exports` | `{ string }?` | Method whitelist enforced by the Guard plugin |
| `Store` | `table?` | Inline datastore definition |
| `Schedule` | `table?` | Inline recurring task -- `{ interval = 60, fn = "tick" }` |
| `Client` | `table?` | Opt-in client exposure -- ArTex auto-wires invoke channels |

---

## Lifecycle Hooks

| Hook | Signature | Description |
|---|---|---|
| `Warmup` | `() -> ()` | Synchronous, no ctx. Constants and upvalues only |
| `Init` | `(ctx) -> ()` | ctx available. Signals, atoms, internal state |
| `Start` | `(ctx) -> ()` | World live. Event connections, peer module calls |
| `Cleanup` | `() -> ()` | Runs on destroy before ArTex disconnects connections |

---

## Client Table

The `Client` table is an opt-in feature for services that want to expose methods directly to clients without manually defining Schema channels. ArTex auto-registers invoke channels on the server and generates a transparent proxy on the client.

### Function shorthand

```lua
PlayerService.Client = {
    GetProfile = function(self, player)
        return PlayerService.GetProfile(player)
    end,
}
```

### With rate limiting

```lua
PlayerService.Client = {
    PurchaseItem = {
        rate    = 1,       -- max 1 call
        per     = 5,       -- per 5 seconds per player
        handler = function(self, player, itemId)
            return ShopService.Purchase(player, itemId)
        end,
    },
}
```

The server-side handler always receives `player` as the first argument after `self`. The client proxy strips it -- the client calls with no player argument.

### Client usage

```lua
-- client -- proxy is auto-injected into ctx
local PlayerService = ctx.GetService("PlayerService")

PlayerService.GetProfile():next(function(profile)
    print(profile.Archive.Level)
end)

PlayerService.PurchaseItem("SwordOfDestiny"):next(function(result)
    print(result.success)
end)
```

---

## Schedule Field

Declares a recurring task inline on the module. The named function is called every `interval` seconds and is automatically cancelled on module destroy.

```lua
local LeaderboardService = {}
LeaderboardService.Schedule = { interval = 60, fn = "refresh" }

function LeaderboardService.refresh()
    -- recalculate leaderboard every 60 seconds
end
```

---

## Full Example

```lua
local PlayerService = {}

PlayerService.Context      = "Server"
PlayerService.Alias        = "PS"
PlayerService.Version      = "1.0.0"
PlayerService.Description  = "Manages player profiles and archive data"
PlayerService.Tags         = { "Core", "Player" }

PlayerService.After        = { "DataService" }
PlayerService.Critical     = false
PlayerService.Optional     = false
PlayerService.Retry        = 1
PlayerService.Timeout      = 20
PlayerService.Verbosity    = "warn"
PlayerService.Exports      = { "GetProfile", "WaitForProfile" }
PlayerService.Flags        = { "PlayerSystemV2" }

PlayerService.Client = {
    GetProfile = function(self, player)
        return PlayerService.GetProfile(player)
    end,
    GetLeaderboard = {
        rate    = 5,
        per     = 60,
        handler = function(self, player)
            return PlayerService.GetLeaderboard()
        end,
    },
}

function PlayerService.Warmup()
    -- constants, upvalues
end

function PlayerService.Init(ctx)
    -- signals, atoms
end

function PlayerService.Start(ctx)
    -- event connections, reactions
end

function PlayerService.Cleanup()
    -- custom teardown
end

return PlayerService
```
