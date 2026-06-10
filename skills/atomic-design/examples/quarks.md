# Quark Examples

Quarks are primitive values. They do not render UI.

## Tailwind Theme Tokens

```css
@import "tailwindcss";

@theme {
  --color-primary-50: #e3f2fd;
  --color-primary-600: #2196f3;
  --color-primary-700: #1976d2;

  --color-surface: #ffffff;
  --color-surface-muted: #f5f5f5;
  --color-foreground: #212121;
  --color-danger: #d32f2f;

  --spacing-field: 0.625rem;
  --spacing-section: 1.5rem;

  --radius-control: 0.375rem;
  --radius-card: 0.75rem;

  --shadow-card: 0 1rem 2rem rgb(33 33 33 / 0.08);
}
```

These variables create Tailwind utilities such as `bg-primary-600`, `text-foreground`, `p-section`, `rounded-control`, and `shadow-card`.

## Typed Token References

```ts
export const tokens = {
  color: {
    primary: 'primary-600',
    foreground: 'foreground',
    danger: 'danger',
  },
  spacing: {
    field: 'field',
    section: 'section',
  },
  radius: {
    control: 'control',
    card: 'card',
  },
} as const;

export type TokenColor = keyof typeof tokens.color;
export type TokenSpacing = keyof typeof tokens.spacing;
export type TokenRadius = keyof typeof tokens.radius;
```

Use typed tokens for tooling, documentation, and prop contracts. Do not build Tailwind class names dynamically from token values; map variants to complete static classes instead so Tailwind can detect them.

## Semantic Utility Aliases

```css
@utility focus-ring {
  @apply outline-none focus-visible:ring-2 focus-visible:ring-primary-600/40 focus-visible:ring-offset-2;
}
```

## Rules

- Quarks should not import components.
- Quarks should be stable and centrally owned.
- Prefer semantic aliases for product meaning and raw scales for system consistency.
- Keep Tailwind classes static and complete; avoid strings like `bg-${color}-600`.

## See Also

- Why quarks extend the base model: `../concepts/fundamentals.md`
- Import boundaries: `../concepts/composition-rules.md`
- Atom examples that consume quarks: `atoms.md`
