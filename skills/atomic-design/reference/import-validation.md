# Import Validation

Use linting to enforce hierarchy instead of relying only on code review.

## ESLint Rule

The `eslint-plugin-atomic-design` package can enforce hierarchical imports.

```json
{
  "plugins": ["atomic-design"],
  "rules": {
    "atomic-design/hierarchical-import": ["error", {
      "levels": ["quarks", "atoms", "molecules", "=organisms", "templates", "pages"],
      "excludes": ["node_modules"],
      "module": "loose"
    }]
  }
}
```

## Configuration Notes

- `quarks` is included before atoms to support design tokens.
- `=organisms` allows organisms to import other organisms.
- `module: "loose"` gives flexibility for sibling module imports.
- Use custom `pathPatterns` when the project does not use standard folder names.

## Example Violations

```tsx
// In molecules/SearchBar.tsx
import { Header } from '../organisms/Header';

// In atoms/Button.tsx
import { FormField } from '../molecules/FormField';
```

## See Also

- Allowed imports: `../concepts/composition-rules.md`
- Directory names used by the rule: `../concepts/naming-and-structure.md`
- Anti-pattern checklist: `anti-patterns.md`
