---
name: reference-draft
description: Draft and test an algorithm before implementing it in the target language. Apply immediately on explicit invocation. Use automatically for substantial, self-contained logic in a less familiar language when Rust or typed Python can model its key constraints. In a familiar language, use when a draft helps verify a substantial algorithm.
---

# Reference Draft

**Explicit invocation selects this workflow.** Start drafting without asking whether to use it. Treat familiarity, change size, and coupling as automatic selection rules only. If neither Rust nor Python can faithfully represent a decisive behavior, isolate the portable part. For an entirely target-specific task, make the smallest faithful executable draft in the target language, such as a minimal Nix module evaluation. Mention the choice briefly.

For automatic selection, treat Go, Rust, Java, JavaScript, Python, SQL, and TypeScript as familiar. Treat other languages as less familiar by default. Work directly for small edits, tightly coupled changes, or semantics that transfer poorly, such as Nix module merging. In familiar languages, work directly by default.

1. **Define the contract.** Read the actual caller, data representation, and target toolchain version. Identify inputs, outputs, invariants, failure behavior, and relevant resource limits. Pick the smallest piece that can run independently.
2. **Choose a faithful draft.** Prefer Rust when its compiler can expose missing states, ownership conflicts, type mismatches, or unhandled errors. Use Python with type hints from the start when a clear executable specification or exact arithmetic helps. Model any target-specific bounds or rounding deliberately.
3. **Test the draft.** Write cases with independently known answers. For a subtle algorithm, use exhaustive enumeration on tiny inputs, a closed-form result, or a simple independent implementation. Compile Rust or type-check Python when available, then exercise the behavior. Turn discoveries from compilation and testing into regression cases.
4. **Translate the logic.** Carry over the contract and cases. Choose idiomatic target types, error handling, and data structures. For bounded arithmetic, check intermediate operations as well as final results. Exercise the target through its normal entry point with the real input format and declared toolchain.
5. **Verify and deliver.** Run the target formatter, linter, build, and relevant tests. Compare outputs and errors against expected results. Investigate disagreements using independent evidence before changing either implementation. Measure on representative inputs when runtime or allocations matter. Keep the draft temporary and deliver target code and useful native tests. Share the draft only when asked.

Consult [Testing and translation lessons](#testing-and-translation-lessons) below when selecting edge cases, diagnosing discrepancies, or evaluating whether drafting helped.

## Testing and translation lessons

| Risk | Check |
|---|---|
| Invalid early exit | Write down which later operations can reverse the condition. In a left-to-right expression search, a subtotal above the goal can still reach it through multiplication by zero. Include the case that reaches 5 via 10 × 0 + 5. |
| Intermediate overflow | Trace the largest intermediate. Joining two 20-digit unsigned integers can exceed even 128 bits before comparison with a 64-bit target. Use checked arithmetic or a bounded representation whose transitions preserve all ways back into range. |
| Silent precision loss | Compare an exact, odd expected integer above 2^53 with the actual stored result. Preserve exact values in fixtures and adapters. A decimal display or JSON float can hide which layer lost precision. |
| Shared mistake | Derive some expectations independently of the draft. Include zero, boundary values, unreachable outcomes, and ordinary examples when the input contract permits them. Preserve discovered counterexamples in native tests. |
| Correct kernel, broken program | Run through the actual entry point. A driver supplying typed values bypasses parsing, line limits, CLI startup, and version-specific APIs. Include a realistic long record or boundary input when relevant. |
| One failure masks others | Record build, load, runtime, and wrong-answer failures separately. Isolate unchanged components for diagnosis and also report the result for the whole program. |
| Correct but unnecessarily slow | Check representative sizes and input distributions. A rotating buffer may be replaced by a cyclic index. Precomputing prefix sums can avoid rescanning segments. Measure both versions on the same input with comparable parsing and cache conditions. |

### If asked to evaluate the technique

Freeze the direct and draft-guided target sources before either sees test results or comparison solutions. Match task, compiler, entry point, input representation, and test oracle. Separate normal cases from deliberate stress cases and flag any case outside the production contract. A sequential second attempt benefits from prior thinking. Use independent contexts or vary the order across tasks when drawing conclusions about the method.

In the Bridge Repair experiment, both Zig versions passed the public examples and ordinary positive-input cases. Only the draft-guided version passed every zero and integer-limit case. This supports testing the invariant explicitly. The experiment leaves open how much improvement came from the extra design pass. Language familiarity guides the choice of workflow. Small samples and another model's results cannot establish a calibrated success rate.
