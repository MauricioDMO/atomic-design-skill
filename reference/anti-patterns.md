# Anti-Patterns

## Over-Atomization

Do not split components so aggressively that each piece has no standalone meaning. A button icon wrapper that only exists for one button may not need to be its own atom.

## Under-Atomization

Do not hide reusable primitives inside organisms. If every section recreates a button, input, or label, extract an atom.

## Upward Imports

Lower levels must not import higher levels. This creates cycles and makes reuse unpredictable.

## Business Logic In Atoms

Atoms should not know product rules, user roles, pricing, permissions, or API state.

## Molecules With Too Many Jobs

A molecule should have one purpose. If it handles search, filters, sorting, and data fetching, it is likely an organism or page concern.

## Generic Organisms With No Context

Organisms should represent meaningful sections. If an organism is named `Section` and accepts every possible slot, it may be a template primitive instead.

## Templates With Real Data Fetching

Templates should define structure. Pages or routes should bind real data.

## See Also

- Core responsibilities: `../concepts/fundamentals.md`
- Dependency boundaries: `../concepts/composition-rules.md`
- ESLint import validation: `import-validation.md`
