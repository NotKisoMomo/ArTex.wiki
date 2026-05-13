# Patterns

---

## Server Boot

```lua
local ArTex = require(ReplicatedStorage.ArTex)
local Keep  = require(ServerStorage.Packages.Keep)

ArTex.configure({
    NetworkManager    = require(ServerStorage.Modules.Network.NetworkManager),
    NetworkController = require(ReplicatedStorage.Client.Modules.Network.NetworkController),
    Verbosity         = "trace",
    Timeout           = 30,
    ContextStructure  = {
        Server = { Host = ServerStorage.Modules,            Structure = { "Services", "Managers" } },
        Client = { Host = ReplicatedStorage.Client.Modules, Structure = { "Controllers" } },
        Shared = { Host = ReplicatedStorage.Shared.Modules, Structure = { "Packages" } },
    },
})

ArTex.Inside("Server", "Packages", "Keep", Keep)
ArTex.setKeep(Keep)

ArTex.priority({
    Services = { "DataService", "PlayerService", "CombatService" },
    Managers = { "NetworkManager", "NotificationManager" },
})

ArTex.compile():next(function()
    print("boot complete in", ArTex.diagnostics.bootTime, "ms")
end)
```

---

## NetworkManager

```lua
local NetworkManager        = {}
NetworkManager.Context      = "Server"
NetworkManager.BootPriority = 0

local _ArTex

function NetworkManager.Start(ctx)
    _ArTex = ctx.ArTex
    local T = _ArTex.Type

    NetworkManager.Channels = {
        Player = _ArTex.channel("Player.Service", {
            Signature = T.string(),
            Data      = T.table(true),
        }, { mode = "reliable" }),

        Combat = _ArTex.channel("Combat.Action", {
            action = T.string(),
            damage = T.number(true),
            target = T.Instance(true),
        }, { mode = "reliable" }),
    }
end

function NetworkManager.Post(channel, player, data)
    channel.post(player, data)
end

function NetworkManager.Broadcast(channel, data)
    channel.postAll(data)
end

function NetworkManager.Handle(channel, callback)
    return channel.subscribe(function(player, data)
        local response = callback(player, data)
        if data.remit then data.remit(response) end
    end)
end

function NetworkManager.Subscribe(channel, callback)
    return channel.subscribe(callback)
end

return NetworkManager
```

---

## Service with Reactive Cache

```lua
local PlayerService   = {}
PlayerService.Context = "Server"
PlayerService.After   = { "DataService" }
PlayerService.Exports = { "GetProfile", "WaitForProfile" }

local _ArTex
local _Network
local _onAdded
local _onRemoving

function PlayerService.Init(ctx)
    _ArTex      = ctx.ArTex
    _onAdded    = _ArTex.signal()
    _onRemoving = _ArTex.signal()
end

function PlayerService.Start(ctx)
    _Network = _ArTex.resolve("NetworkManager")

    local Players = game:GetService("Players")

    local function onPlayerAdded(player)
        _ArTex.await("DataService"):next(function()
            local data = ctx.GetService("DataService").GetData(player)
            if not data then return end

            local profile = { Player = player, Archive = data }
            ctx.Cache.set("Profile." .. player.UserId, profile)

            _ArTex.stream("Profile." .. player.UserId, player)
            _onAdded:fire(player, profile)
        end)
    end

    Players.PlayerAdded:Connect(onPlayerAdded)
    Players.PlayerRemoving:Connect(function(player)
        local profile = PlayerService.GetProfile(player)
        if profile then _onRemoving:fire(player, profile) end
        ctx.Cache.delete("Profile." .. player.UserId)
    end)

    for _, p in Players:GetPlayers() do task.spawn(onPlayerAdded, p) end
end

PlayerService.Client = {
    GetProfile = function(self, player)
        return PlayerService.GetProfile(player)
    end,
}

function PlayerService.GetProfile(player)
    return _ArTex.Cache.get("Profile." .. player.UserId)
end

function PlayerService.WaitForProfile(player)
    local profile = PlayerService.GetProfile(player)
    if profile then
        return _ArTex.promise(function(r) r(profile) end)
    end
    return _onAdded:promiseWhere(function(p) return p == player end)
        :next(function(_, prof) return prof end)
end

function PlayerService.PlayerAdded(fn)    return _onAdded:connect(fn) end
function PlayerService.PlayerRemoving(fn) return _onRemoving:connect(fn) end

return PlayerService
```

---

## Redux Store

```lua
local RoundStore = ArTex.store("Round", {
    state   = "lobby",
    time    = 0,
    players = {},
}, {
    StartRound = function(state, data)
        return { state = "active", time = data.duration, players = data.players }
    end,
    EndRound = function(state)
        return { state = "lobby", time = 0, players = {} }
    end,
    Tick = function(state)
        return { state = state.state, time = state.time - 1, players = state.players }
    end,
})

RoundStore.subscribe(function(new, old)
    if new.state ~= old.state then
        print("round state:", old.state, "->", new.state)
    end
end)

RoundStore.dispatch("StartRound", { duration = 120, players = activePlayers })
```

---

## Reactive Conditions

```lua
-- fires immediately if already true, then re-fires on flag change
ArTex.when({ "NewCombatSystem", "BetaPlayers" }, function()
    print("both flags live")
end)

-- fires when cache key matches value -- reactive
ArTex.when({ Cache = "RoundState", is = "combat" }, function()
    ArTex.Cache.set("CombatActive", true)
end)
```

---

## Controller with Latch

```lua
local HUDController   = {}
HUDController.Context = "Client"
HUDController.After   = { "NetworkController" }

local _ArTex
local _latch

function HUDController.Init(ctx)
    _ArTex = ctx.ArTex
    _latch = _ArTex.latch()
end

function HUDController.Start(ctx)
    local Net = ctx.Net

    Net.Subscribe(Net.Channels.Player, function(data)
        if data.Signature == "PlayerAdded" then
            ctx.Cache.set("LocalArchive", data.Data.Archive)
        end
    end)

    ctx.Cache.watch("LocalArchive", function(new)
        if new then
            -- update HUD
        end
    end)

    _latch:open()
end

function HUDController.awaitReady()
    return _latch:promise()
end

return HUDController
```

---

## Workflow

```lua
ArTex.workflow("PurchaseItem", {
    function(data)
        return ArTex.ask("PlayerService.GetProfile", { player = data.player })
    end,
    function(data, profile)
        if profile.Archive.Coins < data.price then
            error("insufficient funds")
        end
        return ArTex.dispatch("PlayerService.DeductCoins", {
            player = data.player,
            amount = data.price,
        })
    end,
    function(data)
        return ArTex.dispatch("InventoryService.AddItem", {
            player = data.player,
            item   = data.item,
        })
    end,
})

ArTex.runWorkflow("PurchaseItem", {
    player = player,
    item   = "SwordOfDestiny",
    price  = 500,
}):next(function()
    print("purchase complete")
end):catch(function(err)
    warn("purchase failed:", err)
end)
```

---

## Scenario Testing

```lua
local scenario = ArTex.scenario("ProfileLoad", {
    mocks = {
        DataService = {
            GetData = function(player)
                return { Coins = 500, Level = 10 }
            end,
        },
    },
})

scenario.run(function(ctx)
    local PS      = ctx.GetService("PlayerService")
    local profile = ArTex.expect(PS.GetProfile(mockPlayer)).toBeDefined()
    ArTex.expect(profile.Archive.Coins).toBe(500)
    ArTex.expect(profile.Archive.Level).toBe(10)
end):next(function(results)
    print(results.passed .. "/" .. results.total, results.ok and "PASS" or "FAIL")
end)
```

---

## Custom Plugin

```lua
local RoundPlugin  = {}
RoundPlugin.name   = "RoundTracker"
RoundPlugin.version = "1.0.0"

function RoundPlugin:install(artext, opts)
    local rounds  = 0
    local history = {}

    artext.middleware("start", function(ctx, next)
        if ctx.module == "GameManager" then
            rounds += 1
            table.insert(history, { round = rounds, time = os.time() })
        end
        next()
    end)

    artext.onCacheChange("RoundState", function(new)
        artext.extend("rounds", {
            currentState = function() return new end,
        })
    end)

    return {
        count   = function() return rounds end,
        history = function() return table.clone(history) end,
        reset   = function() rounds = 0 history = {} end,
        report  = function()
            print(string.format("[RoundTracker] %d rounds played", rounds))
        end,
    }
end

return RoundPlugin

-- usage
local tracker = ArTex.install(RoundPlugin)
tracker.report()
ArTex.open("RoundTracker", "report")
```

---

## compiled Callback

```lua
ArTex.compiled(function(ctx)
    local PlayerService  = ctx.GetService("PlayerService")
    local NetworkManager = ctx.GetManager("NetworkManager")

    PlayerService.PlayerAdded(function(player, profile)
        print(player.Name, "joined --", profile.Archive.Level)
    end)

    NetworkManager.Broadcast(NetworkManager.Channels.Player, {
        Signature = "ServerReady",
        Data      = { time = os.time() },
    })
end)
```

---

## Feature Flags

```lua
ArTex.setFlag("NewCombatSystem", true)
ArTex.setFlag("BetaUI", false)

local NewCombatManager   = {}
NewCombatManager.Context = "Server"
NewCombatManager.Flags   = { "NewCombatSystem" }

function NewCombatManager.Start(ctx)
    -- only runs if NewCombatSystem is true
end
```
