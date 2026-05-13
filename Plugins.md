# Plugins

---

## Overview

Plugins extend ArTex itself. `ArTex.install()` returns a live handle exposing the methods the plugin declares. Plugins can hook into middleware, extend the ArTex API surface, and declare their own plugin dependencies.

---

## Installing Plugins

```lua
local profiler  = ArTex.install(ArTex.Plugins.Profiler)
local inspector = ArTex.install(ArTex.Plugins.Inspector)
local guard     = ArTex.install(ArTex.Plugins.Guard, { strict = true })

-- use the handle
profiler.report()
profiler.flamegraph()

-- call without holding the handle
ArTex.open("Profiler", "report")

-- retrieve a handle later
local p = ArTex.plug("Profiler")
p.report()
```

---

## Writing a Plugin

```lua
local MyPlugin = {}
MyPlugin.name     = "MyPlugin"
MyPlugin.version  = "1.0.0"
MyPlugin.requires = { "Profiler" }  -- ArTex errors if Profiler isn't installed first

function MyPlugin:install(artext, opts)
    -- hook into lifecycle middleware
    artext.middleware("start", function(ctx, next)
        next()
    end)

    -- hook into compile events
    artext.onCompileStart(function() end)
    artext.onCompileEnd(function() end)
    artext.onModuleStart(function(name) end)
    artext.onModuleError(function(name, phase, err) end)
    artext.onCacheChange("MyKey", function(new, old) end)

    -- extend ArTex API surface
    artext.extend("myplugin", {
        report = function() end,
        reset  = function() end,
    })

    -- return the plugin handle
    return {
        report = function() end,
        reset  = function() end,
    }
end

return MyPlugin
```

```lua
-- after install
ArTex.myplugin.report()
ArTex.open("MyPlugin", "report")
```

---

## Plugin API Surface

Inside `install(artext, opts)`, the `artext` argument exposes:

| Method | Description |
|---|---|
| `artext.middleware(phase?, fn)` | Hook into lifecycle pipeline |
| `artext.onCompileStart(fn)` | Fires before compile begins |
| `artext.onCompileEnd(fn)` | Fires after all modules started |
| `artext.onModuleStart(fn)` | Fires per module as each starts |
| `artext.onModuleError(fn)` | Fires on any module error |
| `artext.onCacheChange(key, fn)` | Fires when a cache key changes |
| `artext.extend(name, methods)` | Extend ArTex API surface |

---

## First-Party Plugins

| Plugin | Description |
|---|---|
| `ArTex.Plugins.Profiler` | Deep timing breakdowns per module and phase with flame graph data |
| `ArTex.Plugins.Inspector` | Live module graph, dependency tree, ctx viewer |
| `ArTex.Plugins.Guard` | Strict tier enforcement and Exports whitelist validation |
| `ArTex.Plugins.HotReload` | Studio only -- reruns Warmup, Init, Start on module change |
| `ArTex.Plugins.DevTools` | Studio widget -- module graph, cache inspector, network monitor |
| `ArTex.Plugins.Logger` | Structured log output with filtering by module, tier, phase, level |
| `ArTex.Plugins.Analytics` | Boot metrics, session metrics, funnel analysis |
| `ArTex.Plugins.Sandbox` | Isolates a module's ctx to only explicitly allowed modules |
| `ArTex.Plugins.RateLimit` | Per-player, per-channel, and per-method rate limiting |
| `ArTex.Plugins.Circuit` | Circuit breaker -- disables a module after N consecutive errors |
| `ArTex.Plugins.Watchdog` | Monitors module health post-boot, restarts unresponsive modules |
| `ArTex.Plugins.Bridge` | Cross-server communication via MessagingService |
| `ArTex.Plugins.Compat` | Import Knit services and controllers directly into ArTex |
| `ArTex.Plugins.Input` | Action registry, context stack, and session system on ctx |
| `ArTex.Plugins.Memory` | Tracks memory usage per module pre and post Start |
| `ArTex.Plugins.Replay` | Records all signals and network events and replays them. Studio only |
| `ArTex.Plugins.Audit` | Logs every module method call with caller, args, and timing |
| `ArTex.Plugins.Telemetry` | Sends boot and error data to an external endpoint |
| `ArTex.Plugins.Permissions` | Role-based access control on module Exports |
| `ArTex.Plugins.StateSync` | Syncs ArTex Cache to clients automatically via Schema |
| `ArTex.Plugins.Rollback` | On compile failure, reverts to last successful compile snapshot |
| `ArTex.Plugins.Queue` | Persistent job queue built on Fabrik.queue, survives recompile |
| `ArTex.Plugins.MockNetwork` | Routes all Schema channels through a mock layer |
| `ArTex.Plugins.Coverage` | Tracks which module methods were called during a session |
| `ArTex.Plugins.Stress` | Runs modules repeatedly to surface memory leaks. Studio only |
| `ArTex.Plugins.Docs` | Auto-generates markdown documentation from module metadata |
| `ArTex.Plugins.TimeMachine` | Full state restore to any previous snapshot |
| `ArTex.Plugins.Tracing` | Distributed tracing across server and client with correlated span IDs |
| `ArTex.Plugins.I18n` | Full localization with pluralization and interpolation |
| `ArTex.Plugins.FeatureFlags` | Runtime feature toggles integrated with module boot conditions |
| `ArTex.Plugins.Chaos` | Randomly delays or errors modules to test resilience. Studio only |
| `ArTex.Plugins.Contracts` | Runtime assertion of module Exports input and output types |
| `ArTex.Plugins.Versioning` | Semver module versioning with incompatibility warnings |
| `ArTex.Plugins.Migration` | Data migrations on boot based on version changes |
| `ArTex.Plugins.RBAC` | Role-based access control integrated with PlayerService |
| `ArTex.Plugins.DataBinding` | Two-way binding between Cache values and Instance properties |
| `ArTex.Plugins.Testing` | Full unit and integration test runner integrated with lifecycle |
| `ArTex.Plugins.Themes` | Theme system for UI modules, integrated with Sleek |
| `ArTex.Plugins.Scheduler` | Recurring task scheduler integrated with module lifecycle |
| `ArTex.Plugins.LiveConfig` | Hot-reload configure() values without recompile |
| `ArTex.Plugins.Keep` | Keep wrapper as a first-party plugin, exposes store on ctx |
| `ArTex.Plugins.UI` | Sleek integration as a first-party plugin |
| `ArTex.Plugins.Notifications` | NotificationManager and Controller as first-party plugins |
| `ArTex.Plugins.Gateway` | Single entry point for all cross-service calls |
| `ArTex.Plugins.Workflow` | Multi-step async workflow engine built on Fabrik.queue |
| `ArTex.Plugins.Performance` | Performance budget enforcement per module |
| `ArTex.Plugins.Firewall` | Blocks specific network channels based on configurable rules |
| `ArTex.Plugins.Security` | Security audit of module Exports and network channels |
| `ArTex.Plugins.Federation` | Multi-server ArTex instances communicating via Bridge |
| `ArTex.Plugins.Streaming` | Loads modules as Roblox instances stream in |
| `ArTex.Plugins.Export` | Exports full ArTex state as JSON for offline analysis |
| `ArTex.Plugins.MultiInstance` | Multiple named ArTex instances with full isolation |
