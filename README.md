# Moody - Roblox State Machine Library

[![Static Badge](https://img.shields.io/badge/build-v1.0.0-black)](https://github.com/TheRealKr3ative)
![Static Badge](https://img.shields.io/badge/stability-stable-green)

Moody is a hierarchical state machine library for Roblox. It provides a fluent builder API, wrapped thenables, middleware, state tagging, and Schema-backed replication -- all in one module. The server owns state. Clients listen.

---

## Table of Contents

* [Features](#features)
* [Installation](#installation)
* [Quick Start](#quick-start)
* [Core Concepts](#core-concepts)
* [API Reference](#api-reference)
* [Builder API](#builder-api)
* [Instance API](#instance-api)
* [Thenables](#thenables)
* [Signals & Listeners](#signals--listeners)
* [Replication](#replication)
* [Middleware](#middleware)
* [Exported Types](#exported-types)
* [Contact](#contact)

---

## Features

* **Fluent Builder:** Define machines with a clean dot-notation chain ending in `.build()`.
* **Hierarchical States:** Use dot-notation like `"Combat.Aiming"` for nested states with automatic LCA-aware entry and exit hook resolution.
* **History States:** Machines remember the last active substate per parent and can resume it automatically.
* **Wrapped Thenables:** Every async operation returns a chainable object with `.next()`, `.catch()`, `.conclude()`, `.timeout()`, and `.cancel()`. No raw promise API leaks out.
* **Middleware:** Intercept any transition with a middleware chain. Not calling `next()` rejects the thenable.
* **State Tagging:** Tag states with arbitrary strings and query the machine by tag at runtime.
* **Batch Posting:** Post a sequence of events in one call. Blocked events are skipped with a warning -- the batch always resolves.
* **Schema Replication:** Moody creates and manages its own Schema channel internally. Server posts, clients listen automatically.
* **Readonly Views:** Hand clients a readonly handle that can read state, listen to signals, and use thenables -- but cannot mutate anything.
* **Pause & Resume:** Halt all transitions and update ticks without destroying the machine.

---

## Installation

Place the Moody module into ReplicatedStorage, then require it on the server. Clients should never post events -- they receive a replicated readonly view automatically when replication is enabled.

```lua
local Moody = require(ReplicatedStorage.Moody)
```

---

## Quick Start

```lua
local Moody = require(ReplicatedStorage.Moody)

local Character = Moody.new("Idle")
    .state("Idle")
    .state("Combat")
    .state("Combat.Aiming",  { tags = { "combat", "ranged" } })
    .state("Combat.Melee",   { tags = { "combat", "melee"  } })
    .state("Stunned")
    .state("Dead")
    .subscribe("engage",    { from = "Idle",         to = "Combat"         })
    .subscribe("aim",       { from = "Combat",        to = "Combat.Aiming"  })
    .subscribe("melee",     { from = "Combat",        to = "Combat.Melee"   })
    .subscribe("disengage", { from = "Combat",        to = "Idle"           })
    .subscribe("stun",      { from = "*",             to = "Stunned"        })
    .subscribe("recover",   { from = "Stunned",       to = "Idle"           })
    .subscribe("die",       { from = "*",             to = "Dead"           })
    .subscribe("respawn",   { from = "Dead",          to = "Idle"           })
    .build()

local machine = Character.spawn({
    replicated = true,
    visibility = "All",
    owner      = player,
})

machine.post("engage")
    .next(function(new, old)
        print("entered:", new)
    end)
    .catch(function(err)
        warn("blocked:", err)
    end)

machine.waitFor("Dead")
    .next(function()
        print("player died")
    end)
    .timeout(300)
```

---

## Core Concepts

### Definitions and Instances
Calling `Moody.new()` starts a builder. Calling `.build()` locks it into a **definition** -- a reusable blueprint with no live state. Calling `.spawn()` on a definition creates a live **machine instance**. You can spawn multiple independent instances from the same definition, one per player for example.

### Hierarchical States
States are expressed with dot-notation. `"Combat.Aiming"` is a child of `"Combat"`. When transitioning between two states that share a common ancestor, Moody computes the lowest common ancestor (LCA) and only fires the minimum required `onExit` and `onEnter` hooks. Transitioning from `Combat.Aiming` to `Combat.Melee` does not exit or re-enter `Combat`.

### History
Moody automatically tracks the last visited substate per parent. Use a trailing dot as a transition target to resume it.

```lua
.on("returnToCombat", { from = "Idle", to = "Combat." })
-- resolves to Combat.Aiming, Combat.Melee, etc. -- wherever the player left off
```

### Thenables
Every mutating operation -- `fire()`, `go()`, `batch()`, `waitFor()`, and friends -- returns a wrapped thenable. This is not a raw Promise. The only surface exposed is `.next()`, `.catch()`, `.conclude()`, `.timeout()`, and `.cancel()`.

### Server Owns State
`fire()` and `go()` are server-only. Calling them from a client will immediately reject the thenable. Clients receive replicated state automatically and can read, listen, and use thenables freely -- they just cannot trigger transitions.

---

## API Reference

### Moody.new
```lua
Moody.new(initial: string) -> Builder
```
Creates a new builder starting from the given initial state. The initial state must be registered with `.state()` before calling `.build()`.

---

## Builder API

### .state
```lua
.state(id: string, config?: StateConfig) -> Builder
```
Registers a state. Config is optional -- a state with no hooks is valid.

| Field | Type | Description |
|-------|------|-------------|
| tags | `{ string }` | Arbitrary tags queryable at runtime via `hasTag` and `withTag`. |
| onEnter | `(ctx) -> ()` | Fires when this state is entered. |
| onExit | `(ctx) -> ()` | Fires when this state is exited. |
| onUpdate | `(dt, machine) -> ()` | Fires every Heartbeat. Auto-connects RunService if any state defines this. |

---

### .subscribe
```lua
.subscribe(event: string, config: EventConfig) -> Builder
```
Registers a named event and its transition rules.

| Field | Type | Description |
|-------|------|-------------|
| from | `string \| { string } \| nil` | Source state or states. `"*"` or nil matches any state. |
| to | `string` | Target state. Append `.` to target the history substate of a parent. |
| guard | `(ctx) -> boolean` | Return false to block the transition. Rejects the thenable. |
| action | `(ctx) -> ()` | Runs after exits and before enters. Good for side effects. |

---

### .data
```lua
.data(initialData: any) -> Builder
```
Sets the initial `machine.data` value for every instance spawned from this definition.

---

### .build
```lua
.build() -> Definition
```
Locks the builder and returns a definition. Validates that the initial state is registered and all transition targets exist. Errors immediately if not.

---

### Definition.spawn
```lua
Definition.spawn(config?: SpawnConfig) -> MachineInstance
```

| Field | Type | Description |
|-------|------|-------------|
| replicated | `boolean` | Enables Schema-backed replication. Default false. |
| visibility | `"All" \| "Owner"` | Who receives replicated state. Default `"All"`. |
| owner | `Player` | Required when visibility is `"Owner"`. |

---

## Instance API

### Posting

* **machine.post(event, data?)** -- Posts a named event. Returns a thenable. Server only.
* **machine.go(stateId, data?)** -- Jumps directly to a state, bypassing event definitions. Returns a thenable. Server only.
* **machine.can(event, data?)** -- Returns true if the event would succeed right now, including guard evaluation.

### Reading State

* **machine.state** -- The current state id string.
* **machine.is(stateId)** -- Exact state match.
* **machine.within(parentId)** -- True if the current state is or is a descendant of parentId.
* **machine.history(parentId)** -- Returns the last active substate of a parent, or nil.
* **machine.hasTag(tag)** -- True if the current state has this tag.
* **machine.withTag(tag)** -- Returns all registered state ids that carry this tag.

### Batch

```lua
machine.batch({ "disengage", "respawn" })
    .next(function(results) end)
```

Posts events sequentially. If an event is blocked, it is skipped with a warning and execution continues. The batch always resolves. You can also pass tables with per-event data.

```lua
machine.batch({
    { event = "die",     data = { cause = "fall" } },
    { event = "respawn", data = { spawnPoint = Vector3.new(0, 5, 0) } },
})
```

### Waiting

* **machine.waitFor(stateId)** -- Resolves when the machine enters this exact state.
* **machine.waitForAny({ stateIds })** -- Resolves when any of the given states is entered.
* **machine.waitUntil(fn)** -- Resolves when the predicate returns true for the current state.

All wait methods return thenables. Chain `.timeout(seconds)` to reject if the condition is never met.

### Snapshot & Restore

* **machine.snapshot()** -- Returns `{ state, data }` -- a plain table safe to send over Schema.
* **machine.restore(snap)** -- Restores state and data from a snapshot without firing any hooks.

### Lifecycle

* **machine.update(dt)** -- Manually tick onUpdate for the current state. Only needed if you opt out of auto-ticking.
* **machine.pause()** -- Blocks `fire()`, `go()`, and `onUpdate`. Does not affect listeners or replication.
* **machine.resume()** -- Resumes from a paused state.
* **machine.readonly()** -- Returns a readonly handle. Can read, listen, and wait -- cannot mutate.
* **machine.destroy()** -- Cleans up RunService connections, Schema channel, and all signals.

---

## Thenables

Every async operation returns a wrapped thenable. Nothing from the internal Promise implementation is exposed.

```lua
machine.post("engage")
    .next(function(new, old, data) end)
    .catch(function(err) end)
    .conclude(function() end)   -- always runs -- success, failure, or cancel
    .timeout(10)                -- rejects if not resolved within 10 seconds
    .cancel()                   -- cancels the pending operation
```

> **Note:** `.conclude()` is the equivalent of `finally`. It always fires regardless of outcome.

---

## Signals & Listeners

All listener methods return a `Connection` with a `:Disconnect()` method.

```lua
-- fires on every successful transition
machine.changed:Connect(function(new, old, data) end)

-- shorthand for changed:Connect
machine.onChange(function(new, old, data) end)

-- fires once when a specific state is reached, then auto-disconnects
machine.once("Dead", function(ctx) end)

-- fires when a named event transitions, regardless of from/to
machine.onTransition("die", function(ctx) end)

-- fires on entry or exit of a specific state
machine.onEnter("Combat", function(ctx) end)
machine.onExit("Combat",  function(ctx) end)
```

---

## Replication

Moody creates and manages its own Schema channel internally. You do not need to wire anything manually.

```lua
-- server -- spawn with replication enabled
local machine = Character.spawn({
    replicated = true,
    visibility = "Owner",
    owner      = player,
})

-- server fires -- replicates automatically
machine.post("engage")

-- swap visibility or owner at runtime
machine.setVisibility("All")
machine.setOwner(newPlayer)

-- pause replication without destroying the machine
machine.pauseReplication()
machine.resumeReplication()

-- grab the internal Schema channel for custom use
local channel = machine.getChannel()
```

Clients receive state updates automatically. No extra code is needed on the client -- but clients can still listen and use thenables freely.

---

## Middleware

Middleware runs on every transition in the order it was registered. You must call `next()` to proceed. Not calling it rejects the thenable for that transition.

```lua
-- global -- runs on every transition
machine.use(function(ctx, next)
    print(ctx.from, "->", ctx.to)
    next()
end)

-- scoped -- only runs for a specific event
machine.use("die", function(ctx, next)
    -- log or gate deaths specifically
    next()
end)
```

The `ctx` object passed to middleware contains `from`, `to`, `data`, `event`, and `machine`.

---

## Exported Types

```lua
export type StateId          = string
export type Visibility       = "All" | "Owner"
export type TransitionContext = { from, to, data, machine }
export type StateConfig      = { tags?, onEnter?, onExit?, onUpdate? }
export type EventConfig      = { from?, to, guard?, action? }
export type SpawnConfig      = { replicated?, visibility?, owner? }
export type Thenable         = { next, catch, conclude, timeout, cancel }
export type Connection       = { Disconnect, Connected }
export type MachineInstance  = { ... }
export type Definition       = { spawn }
```

All types are exported from `Moody/Types.lua` and re-exported by the main module.

---

## Contact

| Platform | Handle |
|---|---|
| Roblox | [Kr3ativeKrayon](https://www.roblox.com/users/1911367519/profile) |
| YouTube | [TotallyKr3ative](https://www.youtube.com/channel/UCpNZQoKVclQ74Pk5GmzdQDA) |
| X (Twitter) | [TotallyNotKr3ative](https://x.com/TheRealKr3ative) |
| Email | [TheRealKr3ative@gmail.com](mailto:TheRealKr3ative@gmail.com) |

---

*Last Updated: May 7, 2026*

---
