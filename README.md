# Development-Time Safety Evaluator

Evaluates how well a library integrates with modern development tools and leverages type systems to catch errors before runtime.

## Overview

This function assesses a library's investment in the development-time experience—writing, refactoring, and IDE-assisted development. It scores libraries from 0.0 (no development-time safety) to 1.0 (exceptional type safety and IDE support), contextualized to the specific project's language ecosystem, team size, timeline, and quality focus.

## Input

The function requires two inputs:

### Library Description
A text description of the library's types, documentation, and IDE support characteristics. Can include information about:
- Type definition coverage and accuracy
- Type system expressiveness (discriminated unions, literal types, generics)
- IDE integration (autocompletion, inline docs, go-to-definition)
- Compile-time error detection capabilities
- Refactoring support
- For dynamic languages: annotation quality, runtime validation, schema definitions

### Project Context
A JSON object with the following required fields:
- **team_experience**: "junior", "intermediate", or "senior"
- **language_ecosystem**: "typescript", "rust", "haskell", "python", "java", "ruby", "php", or "other"
- **project_type**: "prototype", "script", "standard", "large_codebase", or "mission_critical"
- **timeline**: "short_term", "medium_term", or "long_term"
- **team_size**: Number from 1 to 1000
- **quality_focus**: "speed", "correctness", or "balanced"

## Evaluation Dimensions

### Type Safety
- **Type Definition Completeness**: Do all public APIs have types? Are they comprehensive and accurate?
- **Type Accuracy**: Do types faithfully represent runtime behavior?
- **Type Expressiveness**: Use of advanced features (discriminated unions, literal types, generics)?
- **Generic Type Parameters**: Do generics preserve type information through transformations?
- **Escape Hatches**: Minimization of `any`, `unsafe`, `Object`, and equivalents?

### IDE Developer Experience
- **Autocompletion**: Quality and relevance of IDE suggestions?
- **Inline Documentation**: Hover docs present and informative?
- **Go-to-Definition**: Seamless navigation to source/type declarations?
- **Compile-Time Error Detection**: Catches misuse patterns at edit/compile time?
- **Refactoring Support**: Types enable safe automated refactoring?

### Context-Weighted Assessment
Evaluates whether the library's type/IDE investment aligns with its language ecosystem and project context:
- Strongly-typed languages (TypeScript/Rust/Haskell) expect complete type coverage
- Gradually-typed languages (Python/Java) balance type safety with ergonomics
- Dynamically-typed languages (Ruby/PHP) focus on annotations and runtime validation
- Mission-critical systems require ironclad type safety
- Large teams and long timelines increase type safety value
- Prototypes tolerate less comprehensive type coverage

## Output

A single floating-point score from 0.0 to 1.0 representing overall development-time safety and tooling integration, weighted by project context.

## Philosophy

The function embodies the principle that **the best bug is the one that never ships**. A type error caught in the IDE is infinitely cheaper than one caught in production. Type systems that make invalid states unrepresentable provide compounding returns on every line of code written against them.

Development-time safety reflects:
- **Honesty over convenience**: Types accurately represent runtime behavior, even when complex
- **Developer empathy**: Investment in IDE support, documentation, and error messages
- **Ecosystem citizenship**: Following language-specific conventions and standards
- **Least surprise**: Type systems that confirm developer mental models

## Examples

### High-Safety Library (0.9+)
- TypeScript React library with complete type coverage
- Discriminated unions for component props
- Generics preserve type information through composition
- Comprehensive JSDoc with examples
- Perfect IDE autocomplete and go-to-definition
- Mission-critical project context

### Moderate-Safety Library (0.5)
- Python library with ~75% type hints + Pydantic validation
- Good IDE inference but incomplete coverage
- Standard project context with balanced quality focus

### Low-Safety Library (0.1-0.3)
- JavaScript library with no types or JSDoc
- Plain object configuration with no schema
- Minimal IDE assistance beyond syntax highlighting
