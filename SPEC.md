Evaluate how well a library integrates with modern development tools and leverages type systems to catch errors before runtime.

This function assesses the library's investment in the development-time experience—writing, refactoring, and IDE-assisted development.

Input Schema:
- library: Candidate library description (text, image, audio, video, or multimodal composite)
- context: Project context (team_experience, language_ecosystem, project_type, timeline, team_size, quality_focus)

Evaluation Dimensions:

1. TYPE SAFETY:
   - Type Definition Completeness: All public APIs have types? Accurate? Match runtime behavior?
   - Type Accuracy: Do types faithfully represent actual behavior, or do they lie?
   - Type Expressiveness: Use advanced features (discriminated unions, literal types, generics)?
   - Generic Type Parameters: Do generics preserve type information through transformations?
   - Escape Hatches: Is 'any' or equivalent overuse minimized in public APIs?

2. IDE SUPPORT:
   - Autocompletion: Enable effective IDE autocompletion? Accurate suggestions?
   - Inline Documentation: JSDoc/docstrings present and visible in IDE hover?
   - Go-to-Definition: Can developers navigate to source/type definitions?
   - Compile-Time Error Detection: Do type definitions catch common misuse patterns?
   - Refactoring Support: Do types enable safe automated refactoring (rename, extract)?

Dynamically-Typed Language Adaptation:
For Ruby/Python/PHP without strict type systems, evaluate equivalent infrastructure:
- JSDoc/annotation quality and IDE tooling hints
- Runtime validation and schema definitions
- Whether IDE can infer types from runtime behavior

Context Sensitivity:
- For TypeScript/Rust/Haskell teams: Type safety paramount
- For Python/Java teams: Important but balanced with other factors
- For Ruby/PHP teams: Less critical, focus on JSDoc/annotations and runtime hints
- For large codebases: Refactoring support and compile-time detection weighted higher
- For scripts/prototypes: Type safety less critical
- For mission-critical systems: Type safety and compile-time guarantees essential

Output: A single floating-point score from 0.0 to 1.0 representing the quality of development-time safety and tooling integration.

Type: scalar.function