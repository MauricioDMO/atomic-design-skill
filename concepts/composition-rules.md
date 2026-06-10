# Composition Rules

Atomic Design works when dependency direction stays predictable.

## Allowed Imports

```text
quarks    -> no atomic-design imports
atoms     -> quarks
molecules -> quarks, atoms
organisms -> quarks, atoms, molecules, optionally organisms
templates -> quarks, atoms, molecules, organisms
pages     -> quarks, atoms, molecules, organisms, templates
```

## Valid Composition

```tsx
// molecules/FormField.tsx
import { Label } from '@/components/atoms/Label';
import { Input } from '@/components/atoms/Input';

// organisms/Header.tsx
import { NavItem } from '@/components/molecules/NavItem';
import { Button } from '@/components/atoms/Button';

// templates/MainLayout.tsx
import { Header } from '@/components/organisms/Header';
import { Footer } from '@/components/organisms/Footer';
```

## Invalid Composition

```tsx
// atoms/Button.tsx
import { FormField } from '@/components/molecules/FormField'; // invalid

// molecules/SearchForm.tsx
import { Header } from '@/components/organisms/Header'; // invalid
```

## Same-Level Imports

Same-level imports are usually avoided. A practical exception is organisms composing other organisms for large sections. If allowed, make it explicit in lint configuration with `=organisms`.

## State Placement

- Atoms should usually be controlled and stateless.
- Molecules can own transient UI state, such as open/closed or input draft state.
- Organisms can own section-level state and product context.
- Pages own data fetching, route integration, mutations, and cross-section orchestration.

## See Also

- Core responsibilities and classification: `fundamentals.md`
- Naming and directory structure: `naming-and-structure.md`
- ESLint enforcement guidance: `../reference/import-validation.md`
- Anti-patterns caused by boundary violations: `../reference/anti-patterns.md`
