# .NET 10 / C# 14 — Refactor reference

This document lists features available when the target project's `<TargetFramework>` is `net10.0`. **Everything in `net8.md` and `net9.md` is also available** — this file lists only what's new on top.

## C# 14 language features (new in net10)

### Extension members (properties, operators, static members)
Extension *methods* have existed since C# 3. C# 14 adds extension **properties**, **operators**, and **static members** via the new `extension` block syntax:

```csharp
public static class StringExtensions
{
    extension(string? s)
    {
        public bool IsBlank => string.IsNullOrWhiteSpace(s);
        public bool IsLong => s?.Length > 10;
    }

    extension(int[] arr)
    {
        public static int[] operator +(int[] left, int[] right)
            => [..left, ..right];
    }
}

// Usage
string text = "hello";
bool blank = text.IsBlank;       // extension property
int[] combined = a + b;          // extension operator
```

**Refactor use case**: helper methods like `StringHelpers.IsNullOrWhitespace(s)` can become `s.IsBlank` extension properties. Don't force this on every helper — only where the property reads more naturally than the method.

### `field` contextual keyword in property accessors
Eliminates the need for explicit backing fields when accessor logic is simple:

```csharp
// Before
private string _name = "";
public string Name
{
    get => _name;
    set => _name = value ?? throw new ArgumentNullException(nameof(value));
}

// After (C# 14)
public string Name
{
    get;
    set => field = value ?? throw new ArgumentNullException(nameof(value));
}
```

**Refactor use case**: any property with a hand-rolled backing field whose only purpose is to add a simple guard or transformation in the setter. Replace with `field`-backed property.

### `nameof` with unbound generics
```csharp
string name = nameof(List<>);  // "List"
```
Previously required a closed generic like `nameof(List<int>)`. Useful for diagnostics, logging, and source generators.

### Implicit span conversions
Spans, read-only spans, and arrays convert more freely:
```csharp
void Process(ReadOnlySpan<int> data) { /* ... */ }

int[] values = [1, 2, 3];
Process(values);  // implicit conversion, no .AsSpan() needed
```

**Refactor use case**: drop `.AsSpan()` calls when passing arrays to span-typed parameters.

### Partial constructors and partial events
```csharp
public partial class Service
{
    public partial Service(IDependency dependency);
}

public partial class Service
{
    public partial Service(IDependency dependency)
    {
        _dependency = dependency;
    }
}
```
Useful with source generators. Don't introduce unless code uses partial.

### Null-conditional assignment
```csharp
customer?.Order = GetCurrentOrder();  // assigns only if customer is non-null
list?[0] = value;
```
Previously required:
```csharp
if (customer is not null) customer.Order = GetCurrentOrder();
```

**Refactor use case**: condense null-checked assignments wherever it improves readability.

### User-defined compound assignment operators
Authors can now define `+=`, `*=`, etc. directly rather than relying on `+` and an implicit assignment. Mostly relevant for numeric/math libraries.

### Lambda parameter modifiers without explicit type
```csharp
TryParse<int> parser = (text, out value) => int.TryParse(text, out value);
```
The `out`, `ref`, `in`, `scoped` modifiers can be applied without restating the parameter type.

## .NET 10 BCL APIs of note

### LINQ: `LeftJoin` and `RightJoin`
Long-requested. Use these instead of manually doing `GroupJoin` + `SelectMany` + `DefaultIfEmpty`:
```csharp
var result = customers.LeftJoin(orders, c => c.Id, o => o.CustomerId, (c, o) => new { c.Name, o?.Total });
```

### Numeric ordering in string comparison
`StringComparison.OrdinalIgnoreCase` etc. now have ordering variants that sort `"file2.txt"` before `"file10.txt"`. Use the `NumericOrdering` comparison options where natural sort matters.

### JSON Patch improvements
`System.Text.Json` now has first-class JSON Patch support — no need to pull in `Microsoft.AspNetCore.JsonPatch` (Newtonsoft-based).

### ZIP archive async APIs
`ZipArchive.OpenReadAsync`, `ZipArchiveEntry.OpenAsync`. Replace any thread-blocking ZIP I/O patterns.

### Cryptography
Post-quantum algorithm primitives (ML-KEM, ML-DSA) for forward-looking work.

### Globalization noun-first aliases
Some `CultureInfo` / `RegionInfo` members got more discoverable names. Minor — don't aggressively migrate.

### Built-in validation for minimal APIs and Blazor
ASP.NET Core 10 has built-in support for `[Required]`, `[Range]`, etc. on minimal API parameters and Blazor components without manual hookups.

## Refactoring priorities for net10 projects

In addition to everything in `net8.md` and `net9.md`:
1. Convert hand-rolled backing-field properties with simple accessor logic to `field`-backed properties
2. Convert helper static methods that read naturally as properties (e.g., `IsBlank(s)`) to extension properties
3. Replace null-checked assignments with `?.` / `?[]` on the assignment LHS
4. Drop unnecessary `.AsSpan()` calls when passing arrays to span parameters
5. Replace manual left-outer-join patterns with `LeftJoin` / `RightJoin`
6. Replace `Microsoft.AspNetCore.JsonPatch` (Newtonsoft) with `System.Text.Json` JSON Patch in net10