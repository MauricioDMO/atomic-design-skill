# Framework Integration

Atomic Design can be applied in React, Vue, Angular, Svelte, and similar component frameworks. Preserve the same hierarchy even when the framework has its own routing or file conventions.

## React Pattern

```text
src/
  app.css              # @import "tailwindcss" and @theme tokens
  components/
    atoms/Button/
      Button.tsx
      index.ts
    molecules/FormField/
      FormField.tsx
      index.ts
    organisms/Header/
      Header.tsx
      useHeader.ts
      index.ts
    templates/MainLayout/
      MainLayout.tsx
      index.ts
```

## Tailwind Class Helper

For React projects using Tailwind, define one shared class helper outside the atomic hierarchy and use it in components that accept `className`.

```ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Use this helper to combine static variant maps with optional consumer classes. Avoid constructing Tailwind utilities from runtime strings because Tailwind detects classes statically.

## Barrel Exports

```ts
// components/atoms/index.ts
export { Button } from './Button';
export type { ButtonProps } from './Button';

// components/index.ts
export * from './atoms';
export * from './molecules';
export * from './organisms';
export * from './templates';
```

Keep barrel files narrow and intentional. Export component props and public domain shapes, but avoid exporting internal class maps, helper constants, or implementation-only hooks.

Use aggregate barrels such as `components/index.ts` for app/page-level consumption. Inside atomic levels, prefer level-specific or direct imports so lint rules can continue to enforce dependency direction clearly.

## TypeScript Contracts

- Export prop types for every public component.
- Derive variant unions from `as const` maps instead of duplicating string unions by hand.
- Use `ComponentPropsWithoutRef<'button'>` or framework equivalents when wrapping native elements.
- Use `Omit` when a composed component owns props such as `id`, `name`, `aria-describedby`, or `onSubmit`.
- Prefer slots (`ReactNode`, framework slots, render props) for regions that change often across products.

## Hooks

- Hooks that only serve an organism can live beside that organism.
- Shared hooks should live outside the atomic hierarchy or in a project-approved utilities area.
- Avoid atoms depending on hooks that introduce product state.

## Routing Frameworks

- Next.js, Nuxt, Remix, Angular routes, and similar route files often act as pages.
- Keep route loaders, server functions, and mutations at the page or route layer.
- Pass data down into templates and organisms through explicit props.

## See Also

- Directory conventions: `../concepts/naming-and-structure.md`
- Import hierarchy: `../concepts/composition-rules.md`
- Validation configuration: `../reference/import-validation.md`
- Templates and pages: `templates-and-pages.md`
