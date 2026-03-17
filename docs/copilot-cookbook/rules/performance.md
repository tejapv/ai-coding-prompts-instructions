# Performance

This instruction governs performance-oriented decisions across data access, caching, concurrency, memory, and profiling.

## Instruction source

- Source file: `.github/rules/performance.md`

## What this instruction covers

The file provides broad performance guidance including:
- Query optimization and index strategy.
- Caching patterns and invalidation.
- Async/concurrency practices.
- Memory management and large dataset processing.
- API payload/latency considerations.
- Profiling, monitoring, and regression testing.

Much of the source uses placeholders for stack-specific examples and tooling.

## Why it matters

It keeps Copilot from proposing only functionally-correct changes by enforcing measurable efficiency and operational awareness.

## When it applies

Apply for performance-sensitive endpoints, heavy data operations, external service integrations, and architecture changes affecting latency or resource use.

## Key guidance

- Measure before optimizing.
- Prioritize hot paths and bottlenecks.
- Prevent N+1 queries and over-fetching.
- Use async/concurrency patterns appropriate for the target language.
- Monitor regressions through profiling and performance tests.

## Developer implications

Developers should provide workload characteristics, current bottlenecks, and acceptable performance thresholds so Copilot can produce actionable recommendations.

## Example scenario

A high-traffic endpoint is slow due to inefficient data access and repeated external calls; Copilot should propose query/caching changes with verification steps.

## Example usage with Copilot

```text
Apply `.github/rules/performance.md` while reviewing this endpoint change.

Focus:
- query count reduction
- response payload minimization
- cache strategy and invalidation
- measurable before/after metrics
```

## Related prompts or instructions

- [Code Review](../prompts/code-review.md)
- [Feature Implementation](../prompts/feature.md)
- [Migration](../prompts/migration.md)
- [Coding Practices](coding-practices.md)

## Notes

- This instruction refines prompt outputs with performance constraints.
- Generated optimizations still need benchmarking and human validation.
