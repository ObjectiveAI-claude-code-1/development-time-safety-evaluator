# Development-Time Safety Evaluator Tasks

## Task 1: Type System Integration and Completeness

Evaluate the **completeness, accuracy, and expressiveness** of the library's type definitions within its ecosystem.

This task assesses the library's formal contract—how thoroughly and faithfully it uses the type system to encode its API. For statically-typed languages (TypeScript, Rust, Haskell, Java), examine whether types exist for all public APIs, whether they accurately represent runtime behavior (including edge cases, nullable returns, and error conditions), and whether they leverage advanced type features (discriminated unions, literal types, generics, conditional types) to make invalid states unrepresentable. For dynamically-typed languages (Ruby, Python, PHP), examine the equivalent ecosystem infrastructure: comprehensive annotations (YARD docs, type hints, PHPDoc), runtime validation with clear error messages, and schema-based contract enforcement (Pydantic, JSON Schema, dry-types).

**Key signals of HIGH type integration:**
- Every public function, parameter, return value, callback, and configuration option is typed
- Types faithfully represent the full runtime behavior space, including errors and edge cases
- Advanced type features prevent semantic errors (e.g., distinguishing UserID from OrganizationID)
- Generics preserve type information through transformations without "black holes"
- Escape hatches (`any`, `unsafe`, `Object`) are minimized and justified when present
- For dynamic languages: comprehensive annotations, runtime validation, schema definitions

**Key signals of LOW type integration:**
- Significant portions of the public API are untyped or use escape hatches
- Types misrepresent runtime behavior (false promises that breed false confidence)
- Only primitive type annotations; no use of discriminated unions, literal types, or advanced features
- Type information is lost through generic transformations
- For dynamic languages: sparse or absent annotations, no runtime validation, no schema enforcement

**Context sensitivity:**
Weight this task heavily for TypeScript/Rust/Haskell ecosystems where type safety is the primary value proposition. Weight moderately for Python/Java where type systems exist but with different maturity. Weight based on actual tooling infrastructure for Ruby/PHP, recognizing that equivalent safety can be achieved through runtime validation and good annotations.

---

## Task 2: IDE Developer Experience and Tooling Support

Evaluate the quality of **autocompletion, inline documentation, navigation, and real-time error detection** that the library provides within the developer's editor.

This task assesses how the library's type definitions and documentation translate into moment-to-moment developer productivity. Examine whether developers receive complete and relevant autocompletion suggestions when exploring the API, whether hover documentation provides parameter explanations and usage examples at the point of need, whether go-to-definition enables navigation to source or type declarations, and whether the IDE/compiler can catch common misuse patterns at development time (wrong argument order, invalid configuration keys, missing required fields, type mismatches, undefined property access).

**Key signals of HIGH IDE support:**
- Comprehensive autocompletion with descriptive method names, parameter hints, and type information
- Inline documentation (JSDoc, docstrings, doc comments) on every public API with parameter explanations, return value descriptions, and edge case notes
- Go-to-definition works seamlessly with included source maps or well-packaged type declarations
- The type system catches multiple categories of misuse at compile/edit time before any code runs
- Refactoring operations (rename, extract, move) are mechanically safe thanks to precise type definitions
- The library feels like "having a conversation with the API" rather than "consulting external documentation"

**Key signals of LOW IDE support:**
- Autocompletion is absent, incomplete, or provides unhelpful generic suggestions
- No inline documentation; developers must context-switch to web docs to understand basic usage
- Go-to-definition fails or leads to unhelpful generic type definitions
- Most misuse patterns are only detectable at runtime, not at development time
- Refactoring operations are unsafe; renaming or type changes silently break code
- Using the library requires constant external documentation consultation

**Context sensitivity:**
Weight this task heavily for large teams and long-lived codebases where IDE support compounds across many developers and time. Weight moderately for prototypes and scripts where developers can hold full context. Consider the baseline tooling capabilities of the language ecosystem—what's achievable in VS Code with TypeScript differs from what's achievable with Ruby tooling.

---

## Task 3: Context-Weighted Holistic Safety Assessment

Provide a **holistic evaluation of development-time safety** that integrates type system quality and IDE support, weighted by the specific project context and ecosystem expectations.

This task synthesizes the evaluations from Tasks 1 and 2, applying context-sensitive weighting based on the language ecosystem, project characteristics, team size, timeline, and quality focus. For mission-critical systems (financial platforms, medical devices, infrastructure), type safety and compile-time guarantees receive maximum weight. For large codebases and teams, refactoring support and IDE assistance become essential infrastructure. For prototypes and scripts, comprehensive typing overhead may outweigh benefits. The task must calibrate expectations to the language ecosystem—a TypeScript library with pervasive `any` types squanders the ecosystem's advantage, while a Python library with comprehensive type hints and Pydantic validation exceeds ecosystem norms.

**Key signals of HIGH contextualized safety:**
- The library meets or exceeds the type safety norms for its language ecosystem
- Type system and IDE support align with project needs (critical systems get ironclad types; prototypes get reasonable coverage)
- Evidence of **developer empathy**: the library invests in making correct usage easy and incorrect usage difficult
- Evidence of **ecosystem citizenship**: follows language-specific conventions for type declarations, documentation, and tooling integration
- Evidence of **honesty over convenience**: types acknowledge messy reality rather than presenting idealized fiction
- The library demonstrates awareness of its consumers' context through progressive disclosure and appropriate safety defaults

**Key signals of LOW contextualized safety:**
- The library falls short of ecosystem norms (TypeScript library without proper types, Python library without any type hints)
- Type safety investment is mismatched to project context (overengineered types for throwaway scripts, or absent types for mission-critical systems)
- Evidence of **wishful thinking**: complex edge cases are ignored in type definitions; escape hatches are pervasive
- Evidence of **poor citizenship**: doesn't follow ecosystem conventions for packaging, type declarations, or documentation
- The library prioritizes author convenience over consumer safety throughout

**Context sensitivity:**
This task performs the critical integration work—raw type safety and IDE quality scores mean little without context. A Ruby gem with excellent YARD docs and runtime validation scores highly even without TypeScript-level type safety. A TypeScript library with 60% type coverage and pervasive `any` scores poorly despite the ecosystem's capabilities. Weight all dimensions according to: (1) language ecosystem baseline, (2) project timeline and team size, (3) criticality of correctness, (4) developer experience level.
