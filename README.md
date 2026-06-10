# Atomic Design

Methodology and validation guidance for Atomic Design in component-based projects.

## Overview

This plugin provides a single comprehensive skill and validation guidance for implementing Brad Frost's Atomic Design methodology, extended with quarks for design tokens. Atomic Design organizes UI components into a clear hierarchy:

0. **Quarks** - Design tokens (colors, spacing, typography, shadows)
1. **Atoms** - Basic building blocks (buttons, inputs, labels)
2. **Molecules** - Groups of atoms (form fields, search bars)
3. **Organisms** - Complex UI sections (headers, footers, cards)
4. **Templates** - Page layouts without content
5. **Pages** - Templates with real content

Created by [MauricioDMO](https://mauriciodmo.com).

## Skill

This plugin provides one skill:

- **atomic-design** - Atomic Design methodology, hierarchy, quarks, atoms, molecules, organisms, templates, pages, examples, validation, and framework integration patterns

Detailed material is organized inside the skill folder:

- `concepts/` - Core concepts, composition rules, naming, and structure
- `examples/` - Examples for quarks, atoms, molecules, organisms, templates, pages, and framework integration
- `reference/` - Import validation and anti-pattern checklists

## Usage

Invoke it using the Skill tool:

```javascript
Skill("atomic-design:atomic-design")
```

The skill provides a compact entry point and references deeper files for detailed concepts and examples.

## Validation Guidance

This plugin does not install runtime hooks. It provides skill content and ESLint configuration guidance for enforcing proper component import hierarchy with [eslint-plugin-atomic-design](https://github.com/nicksrandall/eslint-plugin-atomic-design).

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

**This plugin's configuration:**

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

## Installation

Install with the Han CLI:

```bash
han plugin install atomic-design
```

Or add to your Claude Code settings manually.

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
