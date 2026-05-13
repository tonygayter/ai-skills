---
name: refactor-dotnet
description: Refactor .NET / C# code to follow Microsoft best practices, DDD, SOLID, and KISS principles. Use this skill whenever the user asks to refactor, clean up, modernize, fix, or improve .NET code — whether a single file, a project, or an entire solution. Trigger on phrases like "refactor-dotnet", "refactor this .NET code", "clean up this C# project", "modernize this codebase", "bring this up to .NET standards", "make this follow best practices", or any request to improve existing C#/.NET code quality. Auto-detects target framework (net8/net9/net10) per project and applies version-appropriate language features. Suggests changes for opinionated patterns (Command Handler, Factory, ResourceManager) rather than forcing them.
---

# Refactor .NET

A skill for refactoring .NET / C# codebases to follow Microsoft best practices, DDD, SOLID, and KISS principles. Detects target framework versions and applies version-appropriate refactors.

## Workflow

Follow these steps in order.

### Step 1: Determine scope

If the user's request does not clearly indicate the scope, **ask** before proceeding:

> "What's the scope of this refactor?
> - **File** — just the file you have open / specified
> - **Project** — a single .csproj
> - **Solution** — all projects in a .sln"

Scope is "obvious" if any of these apply:
- The user references a single file by name → file scope
- The user references a single .csproj or project name → project scope
- The user references a .sln or says "the whole codebase / solution / repo" → solution scope
- Only one project exists in the working directory → project scope

If ambiguous, ask.

### Step 2: Detect target framework(s)

For each project in scope, read its `.csproj` file and locate the `<TargetFramework>` or `<TargetFrameworks>` element. Map it to the appropriate reference:

| TargetFramework value     | Reference to load                  |
|---------------------------|------------------------------------|
| `net8.0`, `net8.0-*`      | `references/net8.md`               |
| `net9.0`, `net9.0-*`      | `references/net9.md`               |
| `net10.0`, `net10.0-*`    | `references/net10.md`              |

For solutions with **multiple projects on different versions**, handle each project with its own reference file. Note the version split in the final summary.

For frameworks **older than net8.0** (e.g., net6.0, net7.0, netstandard2.0, .NET Framework), stop and ask the user. Either:
- The user wants to upgrade the TargetFramework first (out of scope for this skill), or
- The user wants refactors limited to what that older version supports (this skill is not designed for that — warn and confirm before proceeding with a conservative subset).

### Step 3: Read the relevant reference file(s)

Before refactoring any project, read the matching `references/netX.md` file. It tells you which C# language features and .NET APIs are available for that version, so you don't introduce a feature the target framework can't compile.

### Step 4: Plan and propose opinionated changes

Some rules in the rule set below are **opinionated patterns** — they shouldn't be forced onto code that wasn't designed for them. For these, **first scan the code, then propose** before changing:

**Opinionated (propose first):**
- Command Handler pattern with `CommandHandler<TOptions>` base classes
- Factory pattern for complex object creation
- `ResourceManager` with separate `LogMessages` / `ErrorMessages` resource files
- Namespace restructure to `{Core|Console|App|Service}.{Feature}` if the codebase doesn't already follow this

For each opinionated change, present a short proposal:

> "I noticed this project has [observation]. I propose [change] because [reason]. Apply this? (yes / no / skip all opinionated changes)"

If the existing code already uses the pattern, refactor to align with it without asking.

### Step 5: Apply mandatory refactors

These apply everywhere, always, no need to ask. Edit files in place.

See the **Rule set** section below for the full list. Work file-by-file. For each file, apply rules in this order:
1. Fix correctness issues first (async bugs, missing null checks, ArgumentNullException)
2. Modernize language features (version-appropriate — check the reference)
3. Clean up structure (using directives, naming, formatting)
4. Add or improve XML documentation on public surface

### Step 6: Verify the build

After all edits, run:

```bash
dotnet build <path-to-sln-or-csproj> --nologo
```

If the build fails, **diagnose and fix** the regressions caused by the refactor. Do not leave the user with a broken build. If a fix requires judgment calls beyond the rule set, surface it in the summary instead of guessing.

### Step 7: Produce the summary

End with a structured summary:

```
## Refactor summary

**Scope:** <file | project | solution>
**Projects processed:** <count> (net8: X, net9: Y, net10: Z)
**Build status:** ✓ Passing / ✗ Failing — <details>

### Applied automatically
- <count> files updated
- <bullets of categories: async fixes, DI improvements, XML docs added, primary constructors, etc.>

### Proposed and accepted
- <opinionated changes the user said yes to>

### Skipped
- <opinionated changes the user said no to>

### Needs human review
- <anything ambiguous, e.g., "ServiceX has circular dependency — couldn't safely refactor to DI">
```

---

## Rule set

These rules apply across all target frameworks. Version-specific syntax (e.g., primary constructors, collection expressions) is gated by the reference files — only use a feature if the loaded reference confirms it's available.

### Documentation
- Add XML doc comments (`///`) to **all public** classes, interfaces, methods, properties, events
- Include `<param>` for each parameter and `<returns>` for non-void return values
- Include `<exception>` for documented exceptions
- Keep summaries concise and behavior-focused, not implementation-focused

### Namespace structure
- Target structure: `{Core|Console|App|Service}.{Feature}`
- If the codebase already follows this, align new/refactored code to it
- If not, this is an **opinionated change** — propose, don't force

### Dependency injection
- Use **primary constructor syntax** for DI: `public class MyClass(IDependency dependency)` (C# 12+ only — check version reference)
- For pre-C# 12 codebases, use constructor injection with `ArgumentNullException.ThrowIfNull(dependency)` and readonly fields
- Register services in `Program.cs` / `Startup.cs` with appropriate lifetimes:
    - **Singleton**: stateless, thread-safe, expensive to construct
    - **Scoped**: per-request state (web), per-operation state
    - **Transient**: lightweight, no shared state
- Use `Microsoft.Extensions.DependencyInjection` extension method patterns: `services.AddMyFeature(configuration)`
- Every service should have an interface (`IMyService`) for testability
- Prefix interfaces with `I`

### Async / await
- Use `async`/`await` for all I/O and long-running operations
- Async methods return `Task` or `Task<T>` (or `ValueTask<T>` where justified)
- Suffix async methods with `Async`
- Use `ConfigureAwait(false)` in library code (non-UI, non-ASP.NET request contexts)
- Never use `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()` on tasks — replace with `await`
- Propagate `CancellationToken` parameters through async call chains
- Handle async exceptions with try/catch around `await`, not on the unawaited task

### Configuration
- Use strongly-typed configuration classes bound from `IConfiguration`
- Apply validation attributes: `[Required]`, `[NotEmptyOrWhitespace]`, `[Range]`, etc.
- Bind in `Program.cs`: `services.Configure<MyOptions>(configuration.GetSection("MyOptions"))`
- Support `appsettings.json` + environment-specific overrides (`appsettings.Development.json`)
- Inject via `IOptions<T>`, `IOptionsSnapshot<T>`, or `IOptionsMonitor<T>` based on lifetime needs

### Localization / resources
- Use `ResourceManager` for user-facing strings and error messages
- Maintain **separate** `LogMessages.resx` and `ErrorMessages.resx` files
- Access via `_resourceManager.GetString("MessageKey")`
- This is **opinionated** — propose adding ResourceManager if the codebase doesn't use it

### Patterns
- **Command Handler pattern**: generic base class `CommandHandler<TOptions>` for CLI / command-driven code — opinionated, propose first
- **Factory pattern**: for complex object construction with non-trivial logic — opinionated, propose first
- **Interface segregation**: prefer multiple small interfaces over one large interface

### Validation & security
- Validate all external input (user input, file contents, API payloads, config)
- Use parameterized queries for any database access — never string concatenation
- Sanitize inputs used in shell commands, file paths, or external service calls
- For AI/ML operations: validate prompt inputs, sanitize outputs before display, respect rate limits

### SOLID & KISS
- **Single Responsibility**: split classes that mix concerns (e.g., data access + business logic + presentation)
- **Open/Closed**: prefer extension via interfaces and abstractions over modification
- **Liskov**: subtypes must honor the contract of their base
- **Interface Segregation**: small, focused interfaces
- **Dependency Inversion**: depend on abstractions (interfaces), inject them
- **KISS**: prefer the simpler solution; don't introduce abstraction layers without justification
- Avoid duplication via shared base classes or utility methods
- Use domain-meaningful names, not technical ones (`Order`, not `DataItem3`)
- Keep methods short and focused — extract when a method does multiple things

### Resource disposal
- Implement `IDisposable` / `IAsyncDisposable` for types holding unmanaged or expensive resources
- Use `using` declarations (C# 8+) or `using` statements for disposable consumption
- Follow the standard dispose pattern (protected virtual Dispose(bool), GC.SuppressFinalize)

### Code cleanup
- Remove unused `using` directives
- Sort `using` directives (System first, then alphabetical)
- Remove dead code and commented-out blocks (unless clearly marked TODO with context)
- Prefer `var` when the type is obvious from the right-hand side; explicit types when it aids readability

---

## Reference files

Load only the file(s) matching the detected target framework(s):

- `references/net8.md` — C# 12 features, .NET 8 APIs available for refactoring
- `references/net9.md` — C# 13 features, .NET 9 APIs (additive over net8)
- `references/net10.md` — C# 14 features, .NET 10 APIs (additive over net9)