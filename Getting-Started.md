# Getting Started

---

## Installation

Place the `ArTex` folder into `ReplicatedStorage`. Drop `Fabrik` and `Schema` as direct children of the `ArTex` ModuleScript -- they are detected automatically at runtime and pre-wired into every module's ctx.

```
ReplicatedStorage
└── ArTex
    ├── Registry
    ├── Lifecycle
    ├── Cache
    ├── Context
    ├── Middleware
    ├── Diagnostics
    ├── Types
    ├── Fabrik        ← drop here
    └── Schema        ← drop here
```

Require ArTex from your server and client entry scripts:

```lua
local ArTex = require(game:GetService("ReplicatedStorage").ArTex)
```

---

## Project Layout

ArTex scans folders you declare in `ContextStructure`. A typical project looks like this:

```
ReplicatedStorage
├── ArTex
├── Shared
│   └── Modules
│       ├── Packages
│       └── Utility
└── Client
    └── Modules
        ├── Controllers
        ├── Services
        └── Utility

ServerStorage
└── Modules
    ├── Services
    ├── Managers
    └── Network
```

---

## Server Entry

```lua
-- ServerScriptService/Server.lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerStorage     = game:GetService("ServerStorage")

local ArTex = require(ReplicatedStorage.ArTex)
local Keep  = require(ServerStorage.Packages.Keep)

ArTex.configure({
    NetworkManager    = require(ServerStorage.Modules.Network.NetworkManager),
    NetworkController = require(ReplicatedStorage.Client.Modules.Network.NetworkController),
    Verbosity         = "trace",
    Timeout           = 30,
    ContextStructure  = {
        Server = {
            Host      = ServerStorage.Modules,
            Structure = { "Services", "Managers" },
        },
        Client = {
            Host      = ReplicatedStorage.Client.Modules,
            Structure = { "Controllers" },
        },
        Shared = {
            Host      = ReplicatedStorage.Shared.Modules,
            Structure = { "Packages", "Utility" },
        },
    },
})

ArTex.Inside("Server", "Packages", "Keep", Keep)

ArTex.priority({
    Services = { "DataService", "PlayerService" },
    Managers = { "NetworkManager", "CombatManager" },
})

ArTex.compile():next(function()
    print("live in", ArTex.diagnostics.bootTime, "ms")
end)
```

---

## Client Entry

```lua
-- StarterPlayerScripts/Client.lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local ArTex = require(ReplicatedStorage.ArTex)

ArTex.configure({
    NetworkManager    = require(ReplicatedStorage.Client.Modules.Network.NetworkManager),
    NetworkController = require(ReplicatedStorage.Client.Modules.Network.NetworkController),
    Verbosity         = "warn",
    Timeout           = 30,
    ContextStructure  = {
        Client = {
            Host      = ReplicatedStorage.Client.Modules,
            Structure = { "Controllers", "Services" },
        },
        Shared = {
            Host      = ReplicatedStorage.Shared.Modules,
            Structure = { "Packages", "Utility" },
        },
    },
})

ArTex.priority({
    Controllers = { "NetworkController", "HUDController", "CharacterController" },
})

ArTex.compile():catch(function(err)
    warn("[ArTex] client compile failed:", err)
end)
```

---

## Your First Module

A module is any ModuleScript that returns a table. Place it inside a folder that matches your `ContextStructure` -- ArTex will find and boot it automatically.

```lua
-- ServerStorage/Modules/Services/PlayerService.lua
local PlayerService   = {}
PlayerService.Context = "Server"
PlayerService.Tags    = { "Core", "Player" }

local _ArTex
local _Network
local _onAdded

function PlayerService.Init(ctx)
    _ArTex   = ctx.ArTex
    _onAdded = _ArTex.signal()
end

function PlayerService.Start(ctx)
    _Network = _ArTex.resolve("NetworkManager")

    game:GetService("Players").PlayerAdded:Connect(function(player)
        ctx.Cache.set("Profile." .. player.UserId, { Player = player })
        _onAdded:fire(player)
    end)
end

function PlayerService.GetProfile(player)
    return _ArTex.Cache.get("Profile." .. player.UserId)
end

function PlayerService.PlayerAdded(fn)
    return _onAdded:connect(fn)
end

return PlayerService
```

---

## Next Steps

- [Core Concepts](Core-Concepts) -- understand tiers, lifecycle phases, and how ctx works
- [API Reference](API-Reference) -- every method on ArTex
- [Patterns](Patterns) -- real-world examples
