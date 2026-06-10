# Atomic Design Skill

Standalone skill for applying Brad Frost's Atomic Design methodology in component-based UI projects, extended with quarks for design tokens.

## Install

```bash
pnpx skills add MauricioDMO/atomic-design-skill
```

To install globally:

```bash
pnpx skills add MauricioDMO/atomic-design-skill -g
```

## What It Covers

- **Quarks**: design tokens such as colors, spacing, typography, shadows, radii, breakpoints, and animation timing.
- **Atoms**: base UI building blocks such as buttons, inputs, labels, icons, text, badges, avatars, and loaders.
- **Molecules**: focused groups of atoms such as form fields, search forms, nav items, and card headers.
- **Organisms**: standalone UI sections such as headers, footers, sidebars, product cards, data tables, and comment sections.
- **Templates**: page-level layouts with placeholder or slotted content.
- **Pages**: real instances of templates with representative content, data, routing, and user journeys.

## Structure

```text
.
├── SKILL.md
├── concepts/
├── examples/
├── reference/
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Usage

After installation, ask your agent to apply Atomic Design while designing, reviewing, or refactoring a component hierarchy.

Example prompts:

- "Review this React component structure using Atomic Design."
- "Help me split this dashboard UI into atoms, molecules, organisms, templates, and pages."
- "Add import hierarchy rules for quarks, atoms, molecules, organisms, templates, and pages."

## Validation Guidance

This skill does not install runtime hooks. It provides skill content and ESLint configuration guidance for enforcing proper component import hierarchy with [eslint-plugin-atomic-design](https://github.com/nicksrandall/eslint-plugin-atomic-design).

### Hierarchical Import Validation

The `hierarchical-import` rule ensures components only import from lower levels in the hierarchy:

| Level     | Can Import From                               |
|-----------|-----------------------------------------------|
| quarks    | (none - base level)                           |
| atoms     | quarks                                        |
| molecules | quarks, atoms                                 |
| organisms | quarks, atoms, molecules, other organisms     |
| templates | quarks, atoms, molecules, organisms           |
| pages     | quarks, atoms, molecules, organisms, templates|

Note: Organisms can import from other organisms (prefixed with `=` in the config), which is a common pattern for composing complex UI sections.

**Example violations:**

```jsx
// In molecules/SearchBar.jsx
import Header from '../organisms/Header';  // ERROR: molecules cannot import organisms

// In atoms/Button.jsx
import FormField from '../molecules/FormField';  // ERROR: atoms cannot import molecules
```

If you want automatic checks, wire the ESLint rule into the host project's lint script, pre-commit hook, or CI pipeline.

### Configuration Options

The ESLint rule accepts these options:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `levels` | `Array<String\|String[]>` | `['atoms', 'molecules', '=organisms', 'templates', 'pages']` | Hierarchy in order of size. Prefix with `=` to allow same-level imports |
| `excludes` | `Array<RegExpString>` | `['node_modules\/\\w']` | Patterns to ignore |
| `pathPatterns` | `Array<RegExpString>` | - | Custom regex for identifying levels |
| `module` | `'strict' \| 'loose' \| 'off' \| false` | `'loose'` | How to handle sibling module imports |

**Suggested configuration:**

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

Key configuration choices:

- **quarks** included at the start for design token support
- **=organisms** allows organisms to import from other organisms (common pattern)
- **module: "loose"** provides flexibility for sibling module imports

## Requirements

- A component-based project (React, Vue, etc.) with `.jsx` or `.tsx` files
- Node.js and npm (for running ESLint via npx)
- Standard directory structure with atoms, molecules, organisms, templates, pages directories

## Directory Structure Recommendations

### Standard Structure

```text
src/
  app.css                    # Tailwind import and @theme token variables
  quarks/                    # Optional typed token references
    tokens.ts
    index.ts
  components/
    atoms/
      Button/
        Button.tsx
        Button.test.tsx
        Button.stories.tsx
        index.ts
      Input/
      Label/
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

### Alternative Flat Structure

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

## Key Concepts

### Component Hierarchy

Components should only import from lower levels (enforced by eslint-plugin-atomic-design):

- **Quarks**: Design tokens, CSS variables (no imports - base level)
- **Atoms**: Base UI elements that consume quarks for styling
- **Molecules**: Import from quarks and atoms only
- **Organisms**: Import from quarks, atoms, and molecules
- **Templates**: Import from quarks, atoms, molecules, and organisms
- **Pages**: Import from all lower levels

### Naming Conventions

- Use PascalCase for component names
- Use descriptive names that indicate purpose
- Prefix with level for clarity when needed

### Props Flow

Props should flow downward through the hierarchy:

- Atoms receive primitive props and callbacks
- Molecules compose atom props
- Organisms receive domain objects
- Templates receive content slots

## Resources

- [Atomic Design by Brad Frost](https://atomicdesign.bradfrost.com/)
- [Pattern Lab](https://patternlab.io/)
- [Storybook](https://storybook.js.org/)

## License

Apache-2.0
