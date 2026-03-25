# ランタイムコンテナ

**[English](Runtime-Containers)**

全てのランタイムコンテナは `ODC.Runtime` 名前空間にあります。

## PriorityPoolContainer\<T\>

優先度ベースのオブジェクトプール。時間制限とFIFO退去に対応。

```csharp
var pool = new PriorityPoolContainer<BuffData>(maxCapacity: 10);

// 優先度と持続時間を指定して追加
pool.Add(obj, data, priority: 5f, duration: 10f);

// 満杯時は最低優先度を退去
pool.TryAddOrEvict(obj, data, out var evicted, priority: 3f);

// タイマー更新（期限切れを削除）
int expired = pool.Update(deltaTime);
int expired = pool.Update(deltaTime, onExpired: d => HandleExpired(d));

// 検索
pool.TryGetValue(obj, out var data);
pool.UpdatePriority(obj, newPriority);
float pri = pool.GetPriority(obj);

pool.Dispose();
```

## SpatialHashContainer2D / 3D

空間ハッシュによる効率的な近傍検索。

```csharp
var spatial = new SpatialHashContainer2D(cellSize: 10f, capacity: 1000);

spatial.Add(obj, position);
spatial.UpdatePosition(obj, newPosition);

// 近傍検索
var neighbors = spatial.QueryRadius(center, radius);
var nearby = spatial.QueryCell(cellX, cellY);

spatial.Remove(obj);
spatial.Dispose();
```

## RingBufferContainer\<T\>

固定サイズのリングバッファ。満杯時は最古の要素を上書き。

```csharp
var ring = new RingBufferContainer<DamageRecord>(capacity: 64);

ring.Push(new DamageRecord { damage = 50f });
var latest = ring.Peek();       // 最新
var oldest = ring.PeekOldest(); // 最古
ring.TryPop(out var item);
```

## CooldownContainer

GameObject単位のクールダウン管理。

```csharp
var cooldowns = new CooldownContainer(capacity: 100);

cooldowns.StartCooldown(obj, "attack", duration: 1.5f);
bool ready = cooldowns.IsReady(obj, "attack");
float remaining = cooldowns.GetRemaining(obj, "attack");

cooldowns.Update(deltaTime);
cooldowns.Dispose();
```

## TimedDataContainer\<T\>

自動有効期限付きデータ管理。

```csharp
var timed = new TimedDataContainer<StatusEffect>(capacity: 100);

timed.Add(obj, effect, duration: 5f);
timed.Update(deltaTime); // 期限切れを削除
timed.Dispose();
```

## NotifyTimedDataContainer\<T\>

TimedDataContainerのコールバック付き版。

```csharp
var notifyTimed = new NotifyTimedDataContainer<StatusEffect>(capacity: 100);

notifyTimed.Add(obj, effect, duration: 5f);
notifyTimed.Update(deltaTime, onExpired: e => RemoveEffect(e));
notifyTimed.Dispose();
```

## StateMapContainer\<TState\>

GameObject単位のステートマシン。

```csharp
var states = new StateMapContainer<EnemyState>(capacity: 100);

states.SetState(obj, EnemyState.Patrol);
EnemyState current = states.GetState(obj);
bool changed = states.TryChangeState(obj, EnemyState.Attack);

states.Dispose();
```

## GroupContainer\<TGroup\>

グループベースのオブジェクト管理。

```csharp
var groups = new GroupContainer<Team>(capacity: 100);

groups.Add(obj, Team.Red);
var redTeam = groups.GetGroup(Team.Red); // 赤チーム全員
groups.ChangeGroup(obj, Team.Blue);

groups.Dispose();
```

## ComponentCache\<T\>

GetComponentのキャッシュ。

```csharp
var cache = new ComponentCache<Rigidbody>(capacity: 100);

cache.Register(obj); // GetComponent<Rigidbody>()をキャッシュ
Rigidbody rb = cache.Get(obj); // O(1)のキャッシュアクセス

cache.Dispose();
```
---

## 新規コンテナ

以下の11種のコンテナが新たに追加されました。

---

## SparseSetContainer\<T\>

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/SparseSetContainerExample.cs)**

アクティブなエンティティ部分集合を管理する疎密集合。`Span<T>` による連続メモリイテレーション。

```csharp
var set = new SparseSetContainer<EnemyData>(capacity: 256);

set.Set(obj, new EnemyData { Hp = 100 });
bool exists = set.Contains(obj);
set.TryGet(obj, out var data);

// ゼロコピーのref参照
ref var r = ref set.GetRef(obj);
r.Hp -= 10;

// 連続メモリイテレーション（キャッシュフレンドリー）
ReadOnlySpan<EnemyData> values = set.ActiveValues;
ReadOnlySpan<int> hashes = set.ActiveHashes;

set.Remove(obj);
set.Dispose();
```

## ThresholdAccumulatorContainer

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/ThresholdAccumulatorContainerExample.cs)**

エンティティ×キー単位の蓄積器。蓄積値が閾値に達するとトリガー。

```csharp
var acc = new ThresholdAccumulatorContainer(ownerCapacity: 64, entryCapacity: 256);

acc.AddOwner(obj);
acc.Register(obj, keyId: 1, threshold: 100f);

bool triggered = acc.Add(obj, keyId: 1, amount: 60f);  // false (60/100)
triggered = acc.Add(obj, keyId: 1, amount: 50f);        // true  (110 >= 100, 10繰り越し)

float current = acc.Get(obj, keyId: 1);          // 10（繰り越し分）
float normalized = acc.GetNormalized(obj, keyId: 1); // 0.1

acc.RemoveOwner(obj);
acc.Dispose();
```

## WeightedSamplerContainer\<T\>

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/WeightedSamplerContainerExample.cs)**

Walker's Alias法（Voseアルゴリズム）によるO(1)重み付き抽選。ビルド後は不変。

```csharp
var items = new[] {
    new LootItem { Name = "Common" },
    new LootItem { Name = "Rare" },
    new LootItem { Name = "Legendary" }
};
var weights = new[] { 70f, 25f, 5f };

var sampler = WeightedSamplerContainer<LootItem>.Build(items, weights, seed: 42);

LootItem drop = sampler.Sample();           // O(1)

Span<LootItem> picks = stackalloc LootItem[2];
int count = sampler.SampleDistinct(picks, 2);

sampler.Dispose();
```

## BitFlagTableContainer

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/BitFlagTableContainerExample.cs)**

ハッシュキー × `ulong` ビットフラグテーブル。パーミッション、ステータスフラグ等に。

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

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/FixedSlotContainerExample.cs)**

エンティティ毎に固定N個のスロットとカーソル。スキルスロットや装備欄に最適。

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
slots.SwapSlots(obj, 0, 1);

Span<SkillData> allSlots = slots.GetSlots(obj);

slots.Remove(obj);
slots.Dispose();
```

## FactionRelationContainer

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/FactionRelationContainerExample.cs)**

勢力間の関係行列（最大8勢力）。一時的な関係オーバーライドと自動復元に対応。

```csharp
var factions = new FactionRelationContainer();

int human = factions.RegisterFaction();
int orc   = factions.RegisterFaction();
int elf   = factions.RegisterFaction();

factions.Set(human, orc, Relation.Hostile);
factions.Set(human, elf, Relation.Allied);

Relation r = factions.Get(human, orc); // Hostile

factions.SetTemporary(human, orc, Relation.Allied, duration: 10f);

Span<int> hostiles = stackalloc int[8];
int count = factions.GetHostile(human, hostiles);

factions.Tick(deltaTime);
factions.Dispose();
```

## HitDeduplicationContainer

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/HitDeduplicationContainerExample.cs)**

イベント×ターゲットのヒット重複排除。貫通（pierce）対応。

```csharp
var dedup = new HitDeduplicationContainer(capacity: 256);

bool hit = dedup.TryRecord(eventHash: 100, targetHash: 200, maxPierce: 3);  // true
hit = dedup.TryRecord(100, 200, 3);  // false（重複）

int pierce = 3;
dedup.TryRecord(100, 300, ref pierce);  // true, pierce -> 2
dedup.TryRecord(100, 400, ref pierce);  // true, pierce -> 1

int hitCount = dedup.GetHitCount(100); // 3
dedup.Release(100);
dedup.Dispose();
```

## FlagComboLookupContainer\<TEffect\>

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/FlagComboLookupContainerExample.cs)**

フラグ組み合わせ(`ulong`) → エフェクト検索テーブル。ビルド後は不変。組み合わせのビットが全て含まれていればマッチ。

```csharp
var combos = new ulong[] { 0b0011UL, 0b1100UL };
var effects = new[] {
    new Synergy { Name = "Fire+Water" },
    new Synergy { Name = "Earth+Wind" }
};

var lookup = FlagComboLookupContainer<Synergy>.Build(combos, effects);

lookup.TryGet(0b0011UL, out var synergy);   // Fire+Water
lookup.TryGet(0b0111UL, out var synergy2);  // Fire+Water（スーパーセット）
lookup.TryGet(0b0001UL, out var synergy3);  // false（部分一致）

Span<Synergy> results = stackalloc Synergy[8];
int count = lookup.GetAll(0b1111UL, results);

lookup.Dispose();
```

## ScoredCandidateBuffer\<T\>

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/ScoredCandidateBufferExample.cs)**

オーナー単位のスコア付き候補バッファ。候補をスコア付きで登録し、ベストまたはTop-Kを取得。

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

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/MultiPartySequenceContainerExample.cs)**

複数参加者によるステップシーケンス管理。ステップ毎の時間ウィンドウ付き。協力コンボ、QTEチェーン、マルチプレイヤーパズル等に。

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

> **[使用例コード](https://github.com/cushionA/ObjectDataContainer/blob/feature/container-examples/Assets/Script/ObjectDataContainer/Examples/StackableEffectContainerExample.cs)**

エンティティ毎のスタック可能な時限エフェクト。Tickインターバルと期限切れ/Tickコールバック対応。

```csharp
var effects = new StackableEffectContainer<PoisonData>(capacity: 128);

effects.AddOwner(obj);

effects.Apply(obj, effectKey: 1, new PoisonData { Dps = 10f },
    addStacks: 2, duration: 10f, tickInterval: 1f);

effects.Apply(obj, effectKey: 1, new PoisonData { Dps = 10f }, addStacks: 3);

int stacks = effects.GetStacks(obj, effectKey: 1);  // 5
bool active = effects.IsActive(obj, effectKey: 1);

// GCフリーのアクティブエフェクト取得
Span<(int effectKey, PoisonData data, int stacks, float remaining)> buf =
    stackalloc (int, PoisonData, int, float)[8];
int count = effects.GetActiveEffects(obj, buf);
int activeCount = effects.GetActiveCount(obj);

effects.TickAll(deltaTime,
    onTick: (hash, key, data, stacks) => ApplyDamage(hash, data.Dps * stacks),
    onExpire: (hash, key, data) => RemoveVisualEffect(hash, key));

effects.Remove(obj, effectKey: 1);
effects.RemoveOwner(obj);
effects.Dispose();
```
