# Source Generator ガイド

**[English](Source-Generator-Guide)**

## 概要

Source Generatorはstruct/classの定義から高性能コンテナを自動生成します。生成されるコンテナは以下の特徴を持ちます:
- **SoAメモリレイアウト**（Structure of Arrays）によるキャッシュフレンドリーなアクセス
- **UnsafeList\<T\>** によるstruct格納（GCアロケーションゼロ）
- **マネージド配列** によるclass格納
- **ハッシュテーブル** によるO(1)のGameObject検索
- **BackSwap削除** による隙間なしO(1)削除

## 使い方

### 1. データ型を定義

```csharp
public struct EnemyHealth
{
    public float hp;
    public int maxHp;
}

public struct EnemyMovement
{
    public float speed;
}

public class EnemyAI : MonoBehaviour
{
    public float hpRate;
}
```

### 2. コンテナクラスを作成

```csharp
using ODC.Attributes;

[ContainerSetting(
    structType: new[] { typeof(EnemyHealth), typeof(EnemyMovement) },
    classType: new[] { typeof(EnemyAI) }
)]
public partial class EnemyContainer
{
    public partial void Dispose();
}
```

### 3. 生成されるAPI

| メソッド | 説明 |
|--------|-------------|
| `Add(GameObject, ...)` | GameObjectと全データを追加 |
| `Remove(GameObject)` | BackSwap削除（O(1)） |
| `TryGetValue(GameObject, out ...)` | GameObjectから全データを取得 |
| `TryGetByIndex(int, out ...)` | インデックスから全データを取得 |
| `Get{Type}ByIndex(int)` | 特定のstructをrefで取得 |
| `Get{Type}ReadOnly()` | UnsafeList ReadOnlyビュー取得 |
| `Get{Type}sSpan()` | classのSpan取得 |
| `Clear()` | 全要素を削除 |
| `ContainsKey(GameObject)` | 存在確認 |
| `Count` / `MaxCapacity` | 現在の要素数と最大容量 |

### 4. メモリレイアウト

```
[BulkMemoryブロック - 64バイトアライン]
|-- EnemyHealth[]  --|-- EnemyMovement[]  --|
     UnsafeList<T>        UnsafeList<T>

[マネージド配列]
|-- EnemyAI[]  --|
     class[]
```

struct データは単一の連続メモリブロックに格納され、キャッシュ効率が最適化されます。classの参照はマネージド配列に格納されます。

## 制約

- 最大容量: 10,000要素
- structは64バイト以下を推奨
- classは参照型のみ
- 1つの `[ContainerSetting]` クラスにつき1つのコンテナ
