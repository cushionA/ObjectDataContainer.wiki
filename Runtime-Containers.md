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

Spatial hashing for efficient neighbor queries. 2D supports XZ (default) and XY plane modes.

```csharp
var spatial = new SpatialHashContainer2D<EnemyData>(cellSize: 10f, capacity: 1000);

spatial.Add(obj, data);
spatial.Update(); // Re-hashes all elements by current Transform.position

// Query neighbors within radius
Span<EnemyData> results = stackalloc EnemyData[64];
int count = spatial.QueryNeighbors(center, radius, results);

// With distance information
Span<float> distances = stackalloc float[64];
count = spatial.QueryNeighbors(center, radius, results, distances);

spatial.Remove(obj);
spatial.Dispose();
```

## RingBufferContainer\<T\>

Fixed-size circular buffer. Oldest elements are overwritten when full.

```csharp
var ring = new RingBufferContainer<DamageRecord>(capacity: 64);

ring.Push(new DamageRecord { damage = 50f });
var latest = ring.PeekLatest();  // Most recent
var oldest = ring.PeekOldest();  // Oldest
var item = ring[2];              // Index access

// Bulk copy
Span<DamageRecord> dst = stackalloc DamageRecord[64];
int count = ring.CopyTo(dst);

// Zero-copy spans (may be split at wrap boundary)
var (first, second) = ring.AsSpans();
```

## CooldownContainer

Per-GameObject, per-key cooldown management.

```csharp
var cooldowns = new CooldownContainer(capacity: 100);

cooldowns.AddOwner(obj);
cooldowns.StartCooldown(obj, cooldownKey, duration: 1.5f);
bool ready = cooldowns.IsCooldownReady(obj, cooldownKey);
float remaining = cooldowns.GetRemainingTime(obj, cooldownKey);
float ratio = cooldowns.GetCooldownRatio(obj, cooldownKey); // 0.0~1.0

cooldowns.Update(deltaTime);
cooldowns.RemoveOwner(obj);
cooldowns.Dispose();
```

## TimedDataContainer\<T\>

Store data with automatic expiration.

```csharp
var timed = new TimedDataContainer<StatusEffect>(capacity: 100);

timed.Add(obj, effect, duration: 5f);
timed.Update(deltaTime); // Removes expired
timed.TryGetValue(obj, out var data);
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

Per-GameObject state machine with change callbacks.

```csharp
var states = new StateMapContainer<EnemyState>(capacity: 100);

states.Add(obj);
states.SetState(obj, EnemyState.Patrol);
EnemyState current = states.GetState(obj);
states.TryGetState(obj, out EnemyState state);

// Register state change callbacks
states.RegisterCallback(EnemyState.Attack, (hash, prev, next) => OnEnterAttack());
states.Update(deltaTime);

states.Remove(obj);
states.Dispose();
```

## GroupContainer\<TGroup\>

Manage GameObjects by group.

```csharp
var groups = new GroupContainer<Team>(capacity: 100);

groups.Add(obj, Team.Red);
var redTeam = groups.GetGroupObjects(Team.Red); // All red team objects
int count = groups.GetGroupCount(Team.Red);
groups.MoveToGroup(obj, Team.Blue);

groups.ForEachInGroup(Team.Red, hash => ProcessEntity(hash));

groups.Remove(obj);
groups.Dispose();
```

## ComponentCache\<T\>

Cached GetComponent lookups.

```csharp
var cache = new ComponentCache<Rigidbody>(capacity: 100);

// Auto-caches via GetComponent on first call
Rigidbody rb = cache.GetOrCache(obj);

// Manual add
cache.Add(obj, customRigidbody);

// Get from cache only (no GetComponent fallback)
Rigidbody cached = cache.GetCached(obj);

cache.CleanupDestroyed(); // Remove entries for destroyed GameObjects
cache.Dispose();
```

---

## SparseSetContainer\<T\>

A sparse-to-dense set for managing active subsets of entities. Provides contiguous memory iteration via `Span<T>`.

```csharp
var set = new SparseSetContainer<EnemyData>(capacity: 256);

set.Set(obj, new EnemyData { Hp = 100 });
bool exists = set.Contains(obj);
set.TryGet(obj, out var data);

// Zero-copy ref access
ref var r = ref set.GetRef(obj);
r.Hp -= 10;

// Contiguous iteration (cache-friendly)
ReadOnlySpan<EnemyData> values = set.ActiveValues;
ReadOnlySpan<int> hashes = set.ActiveHashes;

set.Remove(obj);
set.Dispose();
```

## ThresholdAccumulatorContainer

Per-entity accumulator with threshold detection. Fires when accumulated value reaches a configurable threshold.

```csharp
var acc = new ThresholdAccumulatorContainer(ownerCapacity: 64);

acc.AddOwner(obj);
acc.Register(obj, keyId: 1, threshold: 100f);

bool triggered = acc.Add(obj, keyId: 1, amount: 60f);  // false (60/100)
triggered = acc.Add(obj, keyId: 1, amount: 50f);        // true  (110 >= 100, carries over 10)

float current = acc.Get(obj, keyId: 1);          // 10 (carry-over)
float normalized = acc.GetNormalized(obj, keyId: 1); // 0.1

acc.RemoveOwner(obj);
acc.Dispose();
```

## WeightedSamplerContainer\<T\>

O(1) weighted random sampling using Walker's Alias Method (Vose's algorithm). Built once, immutable after construction.

```csharp
var items = new[] {
    new LootItem { Name = "Common" },
    new LootItem { Name = "Rare" },
    new LootItem { Name = "Legendary" }
};
var weights = new[] { 70f, 25f, 5f };

var sampler = WeightedSamplerContainer<LootItem>.Build(items, weights, seed: 42);

LootItem drop = sampler.Sample();           // O(1)

var picks = new LootItem[2];
int count = sampler.SampleDistinct(picks, 2);

sampler.Dispose();
```

## BitFlagTableContainer

Hash-keyed table of `ulong` bitflags. Useful for permission systems, status flags, or any bitmask-per-entity pattern.

```csharp
var flags = new BitFlagTableContainer(capacity: 256);

flags.Add(obj);
flags.SetFlag(obj, bitIndex: 3);
flags.ClearFlag(obj, bitIndex: 3);
flags.ToggleFlag(obj, bitIndex: 5);

bool has = flags.HasAll(obj, 0b1010UL);
bool any = flags.HasAny(obj, 0b1010UL);
ulong val = flags.GetFlags(obj);

ulong combined = flags.AggregateAll();

Span<int> results = stackalloc int[16];
int count = flags.QueryHashes(0b0100UL, results);

flags.Remove(obj);
flags.Dispose();
```

## FixedSlotContainer\<T\>

Fixed N slots per entity with a rotating cursor. Ideal for skill slots, equipment, or inventory systems.

```csharp
var slots = new FixedSlotContainer<SkillData>(capacity: 100, slotCount: 4);

slots.Add(obj);
slots.SetSlot(obj, slotIndex: 0, new SkillData { Id = 10 });
slots.SetSlot(obj, slotIndex: 1, new SkillData { Id = 20 });

var skill = slots.GetSlot(obj, 0);

ref var s = ref slots.GetSlotRef(obj, 1);
s.Id = 30;

slots.RotateCursor(obj);
var current = slots.GetAtCursor(obj);
ref var cursorRef = ref slots.GetAtCursorRef(obj);
slots.SwapSlots(obj, 0, 1);

Span<SkillData> allSlots = slots.GetSlots(obj);

slots.Remove(obj);
slots.Dispose();
```

## FactionRelationContainer

Faction-to-faction relation matrix (max 8 factions). Supports temporary relation overrides with auto-revert.

```csharp
var factions = new FactionRelationContainer();

int human = factions.RegisterFaction();
int orc   = factions.RegisterFaction();
int elf   = factions.RegisterFaction();

factions.Set(human, orc, Relation.Hostile);
factions.Set(human, elf, Relation.Allied);
factions.SetOneWay(orc, elf, Relation.Hostile); // Asymmetric

Relation r = factions.Get(human, orc); // Hostile

factions.SetTemporary(human, orc, Relation.Allied, duration: 10f);

Span<int> hostiles = stackalloc int[8];
int count = factions.GetHostile(human, hostiles);

factions.Tick(deltaTime);
factions.Dispose();
```

## HitDeduplicationContainer

Prevents duplicate hit registration per event x target pair. Supports pierce (penetration count).

```csharp
var dedup = new HitDeduplicationContainer(capacity: 256);

bool hit = dedup.TryRecord(eventHash: 100, targetHash: 200, maxPierce: 3);  // true
hit = dedup.TryRecord(100, 200, 3);  // false (duplicate)

int pierce = 3;
dedup.TryRecord(100, 300, ref pierce);  // true, pierce -> 2
dedup.TryRecord(100, 400, ref pierce);  // true, pierce -> 1

int hitCount = dedup.GetHitCount(100); // 3
dedup.Release(100);
dedup.Dispose();
```

## FlagComboLookupContainer\<TEffect\>

Lookup table mapping flag combinations (`ulong`) to effects. Built once, immutable. Matches when all combo bits are present.

```csharp
var combos = new ulong[] { 0b0011UL, 0b1100UL };
var effects = new[] {
    new Synergy { Name = "Fire+Water" },
    new Synergy { Name = "Earth+Wind" }
};

var lookup = FlagComboLookupContainer<Synergy>.Build(combos, effects);

lookup.TryGet(0b0011UL, out var synergy);   // Fire+Water
lookup.TryGet(0b0111UL, out var synergy2);  // Fire+Water (superset)
lookup.TryGet(0b0001UL, out var synergy3);  // false (partial)

Span<Synergy> results = stackalloc Synergy[8];
int count = lookup.GetAll(0b1111UL, results);

lookup.Dispose();
```

## ScoredCandidateBuffer\<T\>

Per-owner candidate evaluation buffer. Submit candidates with scores, retrieve the best or top-K.

```csharp
var buffer = new ScoredCandidateBuffer<TargetInfo>(ownerCapacity: 32, maxCandidatesPerOwner: 8);

buffer.AddOwner(obj);
buffer.BeginEvaluation(obj);

buffer.Submit(obj, new TargetInfo { Id = 1 }, score: 5f);
buffer.Submit(obj, new TargetInfo { Id = 2 }, score: 10f);
buffer.Submit(obj, new TargetInfo { Id = 3 }, score: 3f);

buffer.TryGetBest(obj, out var best, out float bestScore);

Span<TargetInfo> topK = stackalloc TargetInfo[3];
int count = buffer.GetTopK(obj, topK, 3);

buffer.RemoveOwner(obj);
buffer.Dispose();
```

## MultiPartySequenceContainer\<TState\>

Manages multi-participant step sequences with per-step time windows. Used for co-op combos, QTE chains, or multi-player puzzles.

```csharp
var sequences = new MultiPartySequenceContainer<ComboState>(maxSequences: 16);

int seqId = sequences.Begin(
    participantHashes: new[] { player1Hash, player2Hash },
    totalSteps: 3,
    windowPerStep: 5f,
    initialState: new ComboState { ComboId = 42 });

sequences.Advance(seqId, player1Hash, newState);
bool stepped = sequences.Advance(seqId, player2Hash, newState);

sequences.TryGetSequence(seqId, out var state, out int step, out bool completed);
sequences.Tick(deltaTime);
sequences.End(seqId);
sequences.Dispose();
```

## StackableEffectContainer\<TEffect\>

Per-entity stackable timed effects with tick intervals. Supports expire and tick callbacks.

```csharp
var effects = new StackableEffectContainer<PoisonData>(capacity: 128);

effects.AddOwner(obj);

effects.Apply(obj, effectKey: 1, new PoisonData { Dps = 10f },
    addStacks: 2, duration: 10f, tickInterval: 1f);

effects.Apply(obj, effectKey: 1, new PoisonData { Dps = 10f }, addStacks: 3);

int stacks = effects.GetStacks(obj, effectKey: 1);  // 5
bool active = effects.IsActive(obj, effectKey: 1);

// GC-free active effects query
Span<(int effectKey, PoisonData data, int stacks, float remaining)> buf =
    stackalloc (int, PoisonData, int, float)[8];
int count = effects.GetActiveEffects(obj, buf);
int activeCount = effects.GetActiveCount(obj);

effects.TickAll(deltaTime,
    onTick: (int hash, int key, in PoisonData data, int stacks) =>
        ApplyDamage(hash, data.Dps * stacks),
    onExpire: (int hash, int key, in PoisonData data) =>
        RemoveVisualEffect(hash, key));

effects.Remove(obj, effectKey: 1);
effects.RemoveOwner(obj);
effects.Dispose();
```
