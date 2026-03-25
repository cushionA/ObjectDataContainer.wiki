# Runtime Containers

**[日本語版](Runtime-Containers_JP)**

All runtime containers are in the `ODC.Runtime` namespace.

## PriorityPoolContainer\<T\>

A priority-based object pool with optional time limits and FIFO eviction.

```csharp
var pool = new PriorityPoolContainer<BuffData>(maxCapacity: 10);

// Add with priority and optional duration
pool.Add(obj, data, priority: 5f, duration: 10f);

// Add or evict lowest priority
pool.TryAddOrEvict(obj, data, out var evicted, priority: 3f);

// Update timers (removes expired elements)
int expired = pool.Update(deltaTime);
int expired = pool.Update(deltaTime, onExpired: d => HandleExpired(d));

// Query
pool.TryGetValue(obj, out var data);
pool.UpdatePriority(obj, newPriority);
float pri = pool.GetPriority(obj);

pool.Dispose();
```

## SpatialHashContainer2D / 3D

Spatial hashing for efficient neighbor queries.

```csharp
var spatial = new SpatialHashContainer2D(cellSize: 10f, capacity: 1000);

spatial.Add(obj, position);
spatial.UpdatePosition(obj, newPosition);

// Query neighbors
var neighbors = spatial.QueryRadius(center, radius);
var nearby = spatial.QueryCell(cellX, cellY);

spatial.Remove(obj);
spatial.Dispose();
```

## RingBufferContainer\<T\>

Fixed-size circular buffer. Oldest elements are overwritten when full.

```csharp
var ring = new RingBufferContainer<DamageRecord>(capacity: 64);

ring.Push(new DamageRecord { damage = 50f });
var latest = ring.Peek();       // Most recent
var oldest = ring.PeekOldest(); // Oldest
ring.TryPop(out var item);
```

## CooldownContainer

Per-GameObject cooldown management.

```csharp
var cooldowns = new CooldownContainer(capacity: 100);

cooldowns.StartCooldown(obj, "attack", duration: 1.5f);
bool ready = cooldowns.IsReady(obj, "attack");
float remaining = cooldowns.GetRemaining(obj, "attack");

cooldowns.Update(deltaTime);
cooldowns.Dispose();
```

## TimedDataContainer\<T\>

Store data with automatic expiration.

```csharp
var timed = new TimedDataContainer<StatusEffect>(capacity: 100);

timed.Add(obj, effect, duration: 5f);
timed.Update(deltaTime); // Removes expired
timed.Dispose();
```

## NotifyTimedDataContainer\<T\>

Like TimedDataContainer but with expiry callbacks.

```csharp
var notifyTimed = new NotifyTimedDataContainer<StatusEffect>(capacity: 100);

notifyTimed.Add(obj, effect, duration: 5f);
notifyTimed.Update(deltaTime, onExpired: e => RemoveEffect(e));
notifyTimed.Dispose();
```

## StateMapContainer\<TState\>

Per-GameObject state machine.

```csharp
var states = new StateMapContainer<EnemyState>(capacity: 100);

states.SetState(obj, EnemyState.Patrol);
EnemyState current = states.GetState(obj);
bool changed = states.TryChangeState(obj, EnemyState.Attack);

states.Dispose();
```

## GroupContainer\<TGroup\>

Manage GameObjects by group.

```csharp
var groups = new GroupContainer<Team>(capacity: 100);

groups.Add(obj, Team.Red);
var redTeam = groups.GetGroup(Team.Red); // All red team objects
groups.ChangeGroup(obj, Team.Blue);

groups.Dispose();
```

## ComponentCache\<T\>

Cached GetComponent lookups.

```csharp
var cache = new ComponentCache<Rigidbody>(capacity: 100);

cache.Register(obj); // Caches GetComponent<Rigidbody>()
Rigidbody rb = cache.Get(obj); // O(1) cached access

cache.Dispose();
```
