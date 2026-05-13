# Migration

---

## From Knit

Knit and ArTex share the same two-phase idea -- Init then Start -- so the mental model maps directly. The main differences are folder scanning, ctx injection, and networking.

### Boot

**Knit**
```lua
Knit.AddService(require(path.PlayerService))
Knit.AddService(require(path.DataService))

Knit.Start():andThen(function()
    print("started")
end)
```

**ArTex**
```lua
-- no AddService -- ArTex scans the folder automatically
ArTex.configure({
    ...
    ContextStructure = {
        Server = { Host = ServerStorage.Modules, Structure = { "Services" } },
    },
})

ArTex.compile():next(function()
    print("started")
end)
```

---

### Services

**Knit**
```lua
local PlayerService = Knit.CreateService({ Name = "PlayerService", Client = {} })

function PlayerService:KnitInit()
    self.DataService = Knit.GetService("DataService")
end

function PlayerService:KnitStart()
    self.DataService:GetData(player)
end

function PlayerService.Client:GetProfile(player)
    return self.Server:GetProfile(player)
end
```

**ArTex**
```lua
local PlayerService   = {}
PlayerService.Context = "Server"
PlayerService.After   = { "DataService" }

local _DataService

function PlayerService.Init(ctx)
    -- no manual wiring needed
end

function PlayerService.Start(ctx)
    _DataService = ctx.GetService("DataService")
    _DataService.GetData(player)
end

-- client table is optional -- only needed if you want to expose methods directly
PlayerService.Client = {
    GetProfile = function(self, player)
        return PlayerService.GetProfile(player)
    end,
}
```

---

### Key Differences

| | Knit | ArTex |
|---|---|---|
| Service registration | Manual `AddService` | Automatic folder scan |
| Dependency resolution | `Knit.GetService()` -- global | `ctx.GetService()` -- injected |
| Client methods | `Service.Client` table | Optional `Client` table -- same concept |
| Promise API | `.andThen()` | `.next()` |
| Phases | `KnitInit` / `KnitStart` | `Warmup` / `Init` / `Start` |
| Reactive state | None | Built-in Cache atoms |
| Priority | Add order | `ArTex.priority()` map |

### Compat Plugin

If you want to migrate incrementally, the Compat plugin lets you drop existing Knit services and controllers directly into ArTex with zero rewrite:

```lua
ArTex.install(ArTex.Plugins.Compat)

-- existing Knit service works immediately inside ArTex
```

---

## From Nevermore

Nevermore's service bag pattern maps onto ArTex's ctx injection -- `serviceBag:GetService(X)` becomes `ctx.GetService("X")`.

### Boot

**Nevermore**
```lua
local require = require(game:GetService("ReplicatedStorage"):WaitForChild("NevermoreLoader"))
    .bootstrapGame(script.Parent)

local serviceBag = require("ServiceBag").new()
serviceBag:AddService(require("PlayerService"))
serviceBag:Init()
serviceBag:Start()
```

**ArTex**
```lua
-- no per-file bootstrap, no service bag
ArTex.configure({ ... })
ArTex.compile()
```

---

### Services

**Nevermore**
```lua
local require = require(NevermoreLoader).bootstrapService(script)

local PlayerService = {}
PlayerService.ServiceName = "PlayerService"

function PlayerService:Init(serviceBag)
    self._dataService = serviceBag:GetService(require("DataService"))
end

function PlayerService:Start()
    self._dataService:GetData(player)
end
```

**ArTex**
```lua
local PlayerService   = {}
PlayerService.Context = "Server"

function PlayerService.Start(ctx)
    local DataService = ctx.GetService("DataService")
    DataService.GetData(player)
end
```

---

### Key Differences

| | Nevermore | ArTex |
|---|---|---|
| Per-file bootstrap | Required | None |
| Service registration | Manual `AddService` | Automatic folder scan |
| Dependency resolution | `serviceBag:GetService()` | `ctx.GetService()` |
| Reactive primitives | Separate packages | Fabrik built-in |
| Networking | Separate packages | Schema built-in |
| Phase count | 2 | 3 |
| Priority | Add order | `ArTex.priority()` map |

---

## General Migration Tips

- **Start with the entry scripts** -- replace `Knit.Start()` or `serviceBag:Start()` with `ArTex.compile()` first
- **Move services one at a time** -- use `ArTex.Plugins.Compat` for Knit services that aren't ready to migrate yet
- **Replace `GetService` calls** -- `Knit.GetService("X")` and `serviceBag:GetService(X)` both become `ctx.GetService("X")`
- **Replace `.andThen()`** -- swap for `.next()` throughout
- **Drop the Client table as-is** -- ArTex's `Client` table is intentionally similar to Knit's -- it wires up the same way with less boilerplate
- **Use `ArTex.resolve()`** for synchronous peer module access instead of `Knit.GetService()` at the top of a service file
