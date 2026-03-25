# Source Generator Guide

**[日本語版](Source-Generator-Guide_JP)**

## Overview

The Source Generator automatically creates high-performance containers from your struct/class definitions. Generated containers use:
- **SoA memory layout** (Structure of Arrays) for cache-friendly access
- **UnsafeList\<T\>** for struct data (zero GC allocation)
- **Managed arrays** for class data
- **Hash table** for O(1) GameObject lookup
- **BackSwap deletion** for O(1) removal without gaps

## Usage

### 1. Define your data types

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

### 2. Create a container class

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

### 3. Generated API

The generator creates the following methods:

| Method | Description |
|--------|-------------|
| `Add(GameObject, ...)` | Add a GameObject with all data types |
| `Remove(GameObject)` | Remove by BackSwap (O(1)) |
| `TryGetValue(GameObject, out ...)` | Get all data by GameObject |
| `TryGetByIndex(int, out ...)` | Get all data by index |
| `Get{Type}ByIndex(int)` | Get specific struct by ref |
| `Get{Type}ReadOnly()` | Get UnsafeList ReadOnly view |
| `Get{Type}sSpan()` | Get class Span (for classes) |
| `Clear()` | Remove all elements |
| `ContainsKey(GameObject)` | Check existence |
| `Count` / `MaxCapacity` | Current count and max capacity |

### 4. Memory Layout

```
[BulkMemory Block - 64-byte aligned]
|-- EnemyHealth[]  --|-- EnemyMovement[]  --|
     UnsafeList<T>        UnsafeList<T>

[Managed Arrays]
|-- EnemyAI[]  --|
     class[]
```

Struct data is stored in a single contiguous memory block for optimal cache performance. Class references are stored in managed arrays.

## Constraints

- Max capacity: 10,000 elements
- Struct types should be ≤ 64 bytes for optimal performance
- Class types must be reference types
- One container per `[ContainerSetting]` class
