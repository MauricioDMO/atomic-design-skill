# Naming And Structure

Use names that describe purpose rather than implementation details.

## Standard Structure

```text
src/
  app.css              # @import "tailwindcss" and @theme quark tokens
  quarks/
    tokens.ts          # Optional typed token names for components/tools
  components/
    atoms/
      Button/
        Button.tsx
        Button.test.tsx
        Button.stories.tsx
        index.ts
    molecules/
      FormField/
      SearchForm/
    organisms/
      Header/
      Footer/
    templates/
      MainLayout/
    pages/
      HomePage/
```

## Flat Structure

```text
src/
  app.css
  quarks/
    tokens.ts
  components/
    atoms/
      Button.tsx
      Input.tsx
    molecules/
      FormField.tsx
    organisms/
      Header.tsx
```

## Feature Hybrid

```text
src/
  app.css
  quarks/
    tokens.ts
  shared/
    components/
      atoms/
      molecules/
  features/
    checkout/
      components/
        atoms/
        molecules/
        organisms/
      templates/
      pages/
```

## Naming Rules

- Use PascalCase for components: `Button`, `SearchForm`, `ProductCard`.
- Use descriptive names that communicate role: `FormField` beats `InputGroup` when it includes label, input, help, and error.
- Avoid level prefixes unless the project already uses them.
- Keep `index.ts` files as narrow public APIs for each component folder.
- Keep tests and stories beside the component when the project supports colocated files.

## See Also

- Core level definitions: `fundamentals.md`
- Import hierarchy rules: `composition-rules.md`
- Framework-specific placement: `../examples/framework-integration.md`
- Validation configuration: `../reference/import-validation.md`
