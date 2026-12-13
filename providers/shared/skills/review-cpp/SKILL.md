---
---

# C++ Code Review

Arguments: `[target]` (optional) is a file, directory, or git diff range; default is uncommitted changes. `[standard]` (optional) is `cpp17`, `cpp20`, or `cpp23`; default is the build's `CMAKE_CXX_STANDARD` / `-std=`, else C++17. Both are order-free: a `cpp17`/`cpp20`/`cpp23` value is `[standard]`; any other value is `[target]`.

1. Review against the standards below, ordered general to specific; a narrower-scope section overrides a broader one. They are complete here; do not look for rule files. In the C++ section, apply only the row of the resolved standard in the language-standard table.
2. Resolve targets from `[target]` (or uncommitted git changes) and keep only `*.cpp`, `*.cc`, `*.cxx`, `*.hpp`, `*.h`, `*.hxx` files.
3. Verify in two disjoint passes:
   - **Structural**: conformance to the standards below.
   - **Semantic**: behavior, invariants, edge cases, and whether tests independently prove the spec, verified against primary sources (callers/callees, project specs, or web search for external contracts).
4. Report:
   1. **Summary**: overall conformance and the C++ standard used.
   2. **Violations**: each with `path:line`, the violated standard or semantic defect, and why it matters here.
   3. **Simplifications**: tag each `delete:` (dead code), `stdlib:` (dependency replaceable by the standard library), `native:` (library replaceable by a platform built-in), `yagni:` (speculative abstraction or single-caller wrapper), or `shrink:` (logic expressible with simpler primitives); end with `net: -N lines, -M deps` or `Lean already.`
   4. **Fixes**: minimal, copy-paste-ready snippets. Skip style preferences the standards do not cover.
   5. **Verification & Gaps**: primary sources checked and any unverified behavior or coverage gaps.

{{RULE:code}}

{{RULE:native}}

{{RULE:cpp}}
