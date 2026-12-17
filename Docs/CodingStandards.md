# Coding Standards

## Design Principles

- **KISS:** Prefer the simplest design that meets the requirement and preserves correctness. Make control flow and failure behavior easy to follow.
- **YAGNI:** Implement current needs. Avoid speculative extension points, configuration, dependencies, and frameworks.
- **DRY:** Give shared business rules one authoritative implementation. Extract meaningful duplication without coupling unrelated concepts merely because they look similar.
- **SOLID:** Keep responsibilities focused, isolate genuinely variable behavior, preserve substitutability, expose narrow contracts, and depend on abstractions where they improve boundaries or testing. Do not create an interface for every class.
- Favor composition over inheritance. Use inheritance only for a clear substitutable relationship. Apply patterns such as Strategy or Factory when they solve an actual variation or construction problem.
- Separate request orchestration, business rules, external integrations, configuration, and data contracts. Avoid both monolithic services and unnecessary architectural layers.
- Organize code into small, cohesive logical blocks that can be understood and reviewed independently. Separate blocks clearly and extract long or dense methods, loops, branches, and processing blocks into named units when that improves understanding.

## Algorithms and Data Structures

- Choose data structures and algorithms deliberately for readability and computational efficiency. Evaluate time and space complexity for non-trivial loops, searches, joins, grouping, batching, and transformations.
- Avoid accidental O(n²) behavior where a clear O(n) or O(n log n) design is practical. Use collections appropriate to lookup, ordering, uniqueness, and mutation requirements.
- Document non-obvious complexity tradeoffs when material to scale or maintenance. Optimize for expected workloads without premature optimization; complexity gains must justify any loss of clarity.

## C# Conventions

- Follow established C# naming: PascalCase for types, methods, properties, and constants; camelCase for parameters and locals; `_camelCase` for private instance fields; `s_camelCase` for private static fields; and an `I` prefix for interfaces.
- Match surrounding formatting. For new code, use four-space indentation, braces on separate lines, file-scoped namespaces, and descriptive names. Avoid unrelated formatting churn.
- Keep nullable reference types enabled. Express optional values explicitly and validate external data at boundaries. Use the null-forgiving operator only when an established invariant justifies it.
- Use the narrowest practical accessibility. Prefer immutable data and readonly fields; use records for value-oriented contracts and classes for identity, behavior, or owned resources.
- Use enums for finite states and named constants or configuration for policy values. Avoid magic strings and numbers in business logic.
- Choose explicit types when they clarify meaning; use `var` when the type is apparent. Use modern language features when they improve readability, not merely brevity.
- Keep methods cohesive, use guard clauses to reduce nesting, and avoid boolean parameters that obscure materially different operations.
- Use LINQ for clear transformations and queries; use loops when mutation, cancellation, allocation cost, or execution order is clearer. Avoid repeated enumeration of deferred sequences.

## Self-Documenting Code and Documentation

### Descriptive Names

- Choose names that communicate domain meaning and intent for variables, parameters, methods, types, properties, and intermediate results. Prefer `pendingChange` over `record` and `remainingFileCount` over `count` when that context matters.
- Use verbs or verb phrases for operations, such as `FetchRepositoryFilesAsync`, and clear predicates for booleans, such as `hasActiveMessages`. Follow the casing and asynchronous naming conventions in this document.
- Include units when otherwise ambiguous, such as `timeoutSeconds` for a numeric duration. Prefer expressive types such as `TimeSpan` where appropriate; `retryDelay` is sufficient when its type already expresses a duration.
- Avoid cryptic abbreviations, misleading names, and vague placeholders when a precise name is available. Keep names proportionate to their scope; conventional short loop indexes are acceptable when their meaning is obvious.

### XML Documentation

- Use C# XML documentation comments (`///`) immediately above declarations. These are the C# equivalent of docstrings and support IntelliSense and generated API documentation.
- Document public types and members. Also document internal or private types and members when their contracts are non-obvious. Use `<inheritdoc/>` when an inherited contract applies unchanged instead of duplicating its documentation.
- Use `<summary>` to explain purpose and behavior. Add `<param>`, `<returns>`, `<value>`, `<exception>`, and `<remarks>` where applicable to describe meaningful input constraints, return semantics, expected exceptions, side effects, cancellation, resource ownership, and other caller obligations.
- Describe the contract rather than narrating implementation or repeating the member name. For asynchronous methods, describe what completion and any returned value mean. Document behavior callers can rely on; do not invent guarantees.

### Implementation Comments

- Place explanatory comments immediately above a block when intent, invariants, constraints, or non-obvious tradeoffs are unclear from the code. Explain why the behavior is necessary and what must remain true, especially around concurrency, retries, ordering, and recovery.
- Avoid end-of-line and inline comments, comments that merely restate the code, and commented-out obsolete implementations. Do not compress behavior merely to avoid useful explanation.
- Prefer clearer names or smaller cohesive methods when they can express the behavior directly. Keep comments for information that the code alone cannot adequately communicate.

### Keep Documentation Accurate

- Update names, XML documentation, and implementation comments in the same change as the behavior they describe. Remove stale or contradictory explanations.
- Review documentation as part of code review: check that contracts, examples, side effects, and failure behavior match the implementation.

## Dependencies and Resource Ownership

- Prefer constructor injection through the .NET host for new dependencies whose lifecycle or substitution benefits from it. Avoid service locators and hidden dependencies. Do not refactor existing lazy clients solely for stylistic uniformity.
- Reuse thread-safe HTTP and Azure SDK clients with appropriate lifetimes. Do not create a new client for every request or capture scoped services in singletons.
- Make ownership explicit. Dispose owned resources with `using` or `await using`; do not dispose shared clients owned by the host or another component.
- Keep configuration loading and validation centralized. Fail clearly on missing, invalid, or conflicting settings. Keep secrets outside source control.

## Asynchrony and Concurrency

- Use asynchronous APIs for I/O, name asynchronous methods with the `Async` suffix, and propagate `CancellationToken` through operations that support cancellation.
- Avoid `.Result`, `.Wait()`, `async void` outside event handlers, and unobserved fire-and-forget work. Do not wrap asynchronous I/O in `Task.Run`.
- Bound concurrency and operation duration. Protect shared mutable state deliberately and document ownership and synchronization invariants.
- Treat cancellation as part of the operation contract. Keep cleanup bounded and preserve known outcomes even when another resource loses its lock or lease.

## Errors, Logging, and External Contracts

- Validate message shapes, identifiers, URLs, and configuration at trust boundaries. Use explicit serialization contracts and preserve compatibility unless a change is authorized.
- Catch exceptions only to recover, translate with useful context, or perform necessary cleanup. Preserve stack traces with `throw;` and do not silently swallow failures.
- Use structured `ILogger` message templates with stable fields. Log enough context to diagnose failures without exposing credentials or unnecessary sensitive payload data.
- Distinguish definitive rejection from an unknown outcome. Retry only when the operation and observed failure make retry safe; use bounded attempts and honor server retry guidance.

## Verification and Maintenance

- Review the diff for correctness, scope, accidental secrets, and stale documentation.
- For code changes, build the affected project with `dotnet build` and run relevant tests when available. Resolve new warnings rather than suppressing them without justification.
- Add focused behavioral tests for material logic changes, especially batching, validation, state transitions, retry classification, cancellation, and recovery. Exercise failure paths as well as success paths.
- Keep unit tests deterministic and independent of live Azure resources. Run integration tests against explicitly configured resources appropriate to the authorized task.
- For documentation-only changes, check content and links; do not add tests that merely mirror prose or implementation details.
- Report missing test coverage and unavailable checks honestly. Keep dependency changes necessary, reviewable, and compatible with the project's target framework.
- Keep deterministic logic independently testable and run the strongest applicable validation before handoff, proportionate to the change.

Related: [Branch Management](BranchManagement.md).
