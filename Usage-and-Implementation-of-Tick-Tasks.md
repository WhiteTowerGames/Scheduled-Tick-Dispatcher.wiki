# Usage and Implementation of Tick Tasks

This section outlines how to register, manage, and unregister tick-based tasks using **Scheduled Task Dispatcher API**. The system allows precise control over both **client-side** and **server-side** tasks executed during various tick phases.

## 🔁 Tick Phases

The API provides two enums to represent key points in the game loop:

- **`ClientEvents`**:
  - `START_CLIENT_TICK`
  - `END_CLIENT_TICK`
  - `START_CLIENT_WORLD_TICK`
  - `END_CLIENT_WORLD_TICK`
  
- **`ServerEvents`**:
  - `START_SERVER_TICK`
  - `END_SERVER_TICK`
  - `START_SERVER_WORLD_TICK`
  - `END_SERVER_WORLD_TICK`

Each event phase maintains two task lists:
- **Immediate tasks** (executed every tick until complete)
- **Delayed tasks** (start after a specified delay)

---

## ✅ Registering Tick Tasks

### Client Tasks

```java
ClientEvents.registerAt(ClientEvents.START_CLIENT_TICK, minecraft -> {
    // your action here
}, 20); // executes every tick for 20 ticks
```

To delay execution:

```java
ClientEvents.registerAt(ClientEvents.END_CLIENT_TICK, minecraft -> {
    // delayed action
}, 40, 10); // executes for 40 ticks, starts after 10
```

You can also register pre-made task instances - both normal and delayed:

```java
ClientTickTask task = new ClientTickTask(20, mc -> {});
ClientEvents.registerAt(ClientEvents.START_CLIENT_WORLD_TICK, task);
```

### Server Tasks

```java
ServerEvents.registerAt(ServerEvents.END_SERVER_TICK, server -> {
    // do something on the server
}, 30);
```

With delay:

```java
ServerEvents.registerAt(ServerEvents.START_SERVER_WORLD_TICK, server -> {
    // do something later
}, 60, 20); // starts after 20 ticks, runs for 60
```

Likewise, existing (delayed) tasks can be registered:

```java
ServerTickTask task = new ServerTickTask(30, server -> {});
ServerEvents.registerAt(ServerEvents.END_SERVER_WORLD_TICK, task);
```

---

## ❌ Unregistering Tasks

You can remove a task from a phase manually:

```java
ClientEvents.unregister(task, ClientEvents.END_CLIENT_TICK);
ServerEvents.unregister(task, ServerEvents.START_SERVER_TICK);
```

To automatically clean up completed tasks, the mod runs:

```java
ClientEvents.unregisterCompletedTasks();
```
## ⚠️ Task Limits

Each phase enforces a **maximum of 30 tasks** (immediate + delayed). When this limit is exceeded, the dispatcher logs an error and refuses to register new tasks for that phase.

```text
Max tasks reached for END_CLIENT_TICK. Task not registered.
```

## 🎯 Best Practices
- Avoid long-running or expensive operations per tick.
- Use delay wisely for performance-heavy effects.