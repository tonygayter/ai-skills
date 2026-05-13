# .NET 9 / C# 13 — Refactor reference

This document lists features available when the target project's `<TargetFramework>` is `net9.0`. **Everything in `net8.md` is also available** — this file lists only what's new on top.

## C# 13 language features (new in net9)

### `params` collections beyond arrays
`params` now works with any collection type that supports collection expressions:
```csharp
public void Log(params ReadOnlySpan<string> messages) { /* ... */ }
public void Add(params IEnumerable<int> items) { /* ... */ }
```
This avoids array allocation in hot paths. When refactoring, prefer `params ReadOnlySpan<T>` for performance-sensitive APIs.

### New `lock` type and `System.Threading.Lock`
.NET 9 introduces a dedicated `Lock` type with better performance than monitor-based locking on a plain `object`:
```csharp
private readonly Lock _lock = new();

public void DoWork()
{
    lock (_lock)
    {
        // ...
    }
}
```
The compiler recognizes `Lock` and uses the optimized `EnterScope()` path. **Refactor any `private readonly object _lock = new();` patterns to `Lock` in net9 projects.**

### `\e` escape sequence
For ESC character (0x1B), used in ANSI terminal codes:
```csharp
Console.Write("\e[31mRed text\e[0m");
```

### Method group natural type improvements
More cases where overload resolution figures out the right delegate type without explicit casts. Mostly relevant for LINQ-style code passing method groups.

### Implicit index access in object initializers
```csharp
var buffer = new Buffer { [^1] = 42 };  // last element
```

### `ref` and `unsafe` in iterators and async methods
You can now use `ref` locals and `unsafe` blocks inside `async` and iterator methods (previously forbidden). Useful for interop but rarely a refactor target.

### `allows ref struct` generic constraint
```csharp
public void Process<T>(T value) where T : allows ref struct { }
```
Lets generics accept `ref struct` types like `Span<T>`. Mainly for library authors — rarely needed in app refactors.

### Partial properties and indexers
```csharp
public partial class Repository
{
    public partial int Count { get; }
}
```
Useful with source generators. Don't introduce unless code already uses partial.

### Overload resolution priority
`[OverloadResolutionPriority]` attribute lets library authors guide which overload wins. Don't add unless you're maintaining a library that needs it.

## .NET 9 BCL APIs of note

### `OrderedDictionary<TKey, TValue>`
Finally generic. Replace any `OrderedDictionary` (non-generic) usage with the generic version in net9 projects.

### `ReadOnlySet<T>`
Wrapper for exposing read-only views of sets, analogous to `ReadOnlyCollection<T>`.

### `Lock` (covered above)

### LINQ additions
- `CountBy`, `AggregateBy`: more efficient grouped aggregation
- `Index()`: enumerate with index without `Select((x, i) => ...)`:
  ```csharp
  foreach (var (index, item) in items.Index()) { /* ... */ }
  ```

### `TimeSpan.From*` overloads taking `int`
Avoids implicit `double` conversion bugs:
```csharp
TimeSpan.FromSeconds(5);   // works in net8 with double, but...
TimeSpan.FromSeconds(5, 0); // new precise overloads in net9
```

### `Task.WhenEach`
Stream tasks in completion order:
```csharp
await foreach (var task in Task.WhenEach(tasks))
{
    var result = await task;
}
```
Replace patterns like `while (tasks.Any()) { var t = await Task.WhenAny(tasks); tasks.Remove(t); ... }` with this.

### `SearchValues<string>`
Now supports strings, not just chars (which was net8). Use for fast multi-string contains.

### Built-in OpenAPI document generation
`Microsoft.AspNetCore.OpenApi` replaces older Swashbuckle-driven setups in many cases. Don't aggressively migrate — just don't introduce new Swashbuckle code in net9.

### Hybrid cache
`HybridCache` (in preview through .NET 9) unifies in-memory + distributed caching. Mention as an opportunity, don't force the migration.

## Refactoring priorities for net9 projects

In addition to everything in `net8.md`:
1. Replace `private readonly object _lock = new();` with `private readonly Lock _lock = new();`
2. Replace non-generic `OrderedDictionary` with `OrderedDictionary<,>`
3. Replace `Select((x, i) => ...)` index-tracking patterns with `.Index()`
4. Replace `Task.WhenAny` loops with `Task.WhenEach`
5. Use `params ReadOnlySpan<T>` for hot-path varargs