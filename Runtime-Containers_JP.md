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
