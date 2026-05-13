# .NET 8 / C# 12 — Refactor reference

This document lists language features and APIs available when the target project's `<TargetFramework>` is `net8.0`. Only use these features (and earlier) when refactoring a net8.0 project.

## C# 12 language features (available)

### Primary constructors (non-record types)
Use for DI:
```csharp
public class OrderService(IRepository repository, ILogger<OrderService> logger)
{
    public async Task<Order> GetAsync(int id, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(repository);
        // use repository directly
    }
}
```
Parameters are in scope throughout the class body. They do not generate public properties. For backwards-compatible explicit fields, capture them: `private readonly IRepository _repository = repository;`.

### Collection expressions
```csharp
int[] numbers = [1, 2, 3, 4];
List<string> names = ["Alice", "Bob"];
ReadOnlySpan<int> span = [1, 2, 3];
```
Use the spread operator `..` to combine:
```csharp
int[] combined = [..first, ..second, 99];
```

### Default lambda parameters
```csharp
var increment = (int x, int step = 1) => x + step;
```

### `ref readonly` parameters
```csharp
void Process(ref readonly LargeStruct value) { /* ... */ }
```

### Alias any type
```csharp
using Coordinates = (double Latitude, double Longitude);
using IntList = System.Collections.Generic.List<int>;
```

### Inline arrays
For high-performance fixed-size buffers. Rarely needed in typical refactors — leave alone unless the existing code uses them.

### Experimental attribute
`[Experimental("DIAG_ID")]` — used by libraries to mark unstable APIs. Don't add unless code already uses it.

## C# 11 features (also available)

- Raw string literals (`"""..."""`)
- `required` members
- File-scoped types (`file` modifier)
- List patterns: `is [1, 2, ..]`
- Generic math interfaces (`INumber<T>`, etc.)
- UTF-8 string literals (`"text"u8`)
- `nameof(parameter)` inside attributes

## C# 10 and earlier features (baseline)

These are mature and should be assumed available across all supported versions:
- File-scoped namespaces (`namespace Foo;` — **use these**, not block scope)
- Global using directives
- Record types and `record struct`
- Top-level statements
- Pattern matching (type, property, relational, logical)
- Init-only setters
- Target-typed `new` (`List<Item> items = new();`)
- Nullable reference types (enable via `<Nullable>enable</Nullable>`)
- `using` declarations (`using var stream = File.OpenRead(...);`)
- Switch expressions
- Tuples and deconstruction

## .NET 8 BCL APIs of note

### Time abstractions
- `TimeProvider` (abstract base) and `TimeProvider.System` — inject this instead of using `DateTime.UtcNow` directly. Improves testability.

### `IHostedService` / `BackgroundService`
For long-running background work. Register with `services.AddHostedService<MyWorker>()`.

### Keyed services in DI
```csharp
services.AddKeyedSingleton<ICache, RedisCache>("redis");
services.AddKeyedSingleton<ICache, MemoryCache>("memory");

public class Service([FromKeyedServices("redis")] ICache cache) { }
```

### `FrozenSet<T>` / `FrozenDictionary<TKey, TValue>`
For read-heavy collections built once and never modified. Faster lookups than `HashSet`/`Dictionary`.

### `System.Threading.Lock`
.NET 9 only — do **not** suggest for net8.0. Use `object` lock targets in net8.

### `ArgumentNullException.ThrowIfNull` and `ArgumentException.ThrowIfNullOrEmpty`
Use these instead of manual null checks:
```csharp
ArgumentNullException.ThrowIfNull(input);
ArgumentException.ThrowIfNullOrWhiteSpace(name);
```

### `IConfiguration` binding with validation
```csharp
services.AddOptions<MyOptions>()
    .Bind(configuration.GetSection("MyOptions"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

## Things NOT available in net8 (do not introduce)

- `field` keyword in property accessors (C# 14 / net10 only)
- Extension members beyond methods — properties, operators, static members (C# 14 only)
- Partial constructors / partial events (C# 14 only)
- Implicit span conversions (C# 14 only)
- `System.Threading.Lock` (.NET 9+ only)
- `params` for `IEnumerable<T>` and collection types beyond arrays (C# 13 only)
- `allows ref struct` generic constraint (C# 13 only)
- Discriminated union types (not yet shipped at any version)

## Refactoring priorities for net8 projects

When modernizing a net8 project, prioritize in this order:
1. File-scoped namespaces (low risk, high readability win)
2. Primary constructors for DI-heavy classes
3. Collection expressions where they simplify initialization
4. `ArgumentNullException.ThrowIfNull` replacing manual null checks
5. Convert `DateTime.UtcNow` usage to `TimeProvider` (if testability matters)
6. Keyed services for cases with multiple implementations of the same interface