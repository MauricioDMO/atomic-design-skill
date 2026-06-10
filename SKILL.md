---
name: atomic-design
description: Use when applying Atomic Design, design systems, component hierarchy, quarks, atoms, molecules, organisms, templates, pages, UI component organization, or framework integration patterns.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# Atomic Design

Use this skill to design, review, or refactor component-based UI systems using Brad Frost's Atomic Design methodology, extended with quarks for design tokens.

## Core Model

Atomic Design is a hierarchy and mental model, not a strictly linear process. Use it to move between small reusable parts and complete product screens:

0. **Quarks**: design tokens and primitive values, such as colors, spacing, typography, shadows, radii, breakpoints, and animation timing.
1. **Atoms**: indivisible UI components, such as buttons, inputs, labels, icons, text, badges, avatars, and loaders.
2. **Molecules**: focused groups of atoms, such as form fields, search forms, nav items, card headers, media objects, and button groups.
3. **Organisms**: distinct UI sections composed from molecules and atoms, such as headers, footers, sidebars, product cards, data tables, and comment sections.
4. **Templates**: page-level layouts that arrange organisms with placeholder or slotted content.
5. **Pages**: real instances of templates with representative content and product data.

## Import Hierarchy

Components should only depend downward:

| Level | May Import From |
| --- | --- |
| quarks | nothing |
| atoms | quarks |
| molecules | quarks, atoms |
| organisms | quarks, atoms, molecules, optionally same-level organisms |
| templates | quarks, atoms, molecules, organisms |
| pages | quarks, atoms, molecules, organisms, templates |

When in doubt, move reusable behavior down and product-specific orchestration up.

## Decision Guide

- Use **quarks** for values, not rendered UI.
- Use **atoms** when the component is reusable, self-contained, and cannot be split without losing meaning.
- Use **molecules** when multiple atoms collaborate for one focused UI purpose.
- Use **organisms** when a component represents a standalone section or owns product context.
- Use **templates** when defining layout structure without binding to real content.
- Use **pages** when validating real content, data, routing, and user journeys.

## Tailwind CSS V4 Guidance

- Prefer CSS-first tokens with `@import "tailwindcss"` and `@theme` in the app stylesheet.
- Define semantic token utilities through `@theme` names such as `--color-surface`, `--spacing-section`, `--radius-card`, and `--shadow-card`.
- Keep class names static and complete; use variant maps like `{ primary: 'bg-primary-600 text-surface' }` instead of `bg-${color}-600`.
- Use `@utility` for custom semantic utilities that cannot be represented cleanly with tokens or inline utilities.
- For reusable components that accept `className`, prefer a shared `cn()` helper backed by `clsx` and `tailwind-merge`.
- If components or examples live outside Tailwind's automatic source detection, register those paths with Tailwind's source configuration before relying on generated utilities.

## References

- Methodology and structure: `concepts/fundamentals.md`
- Composition rules and dependency boundaries: `concepts/composition-rules.md`
- Naming and directory conventions: `concepts/naming-and-structure.md`
- Quark examples: `examples/quarks.md`
- Atom examples: `examples/atoms.md`
- Molecule examples: `examples/molecules.md`
- Organism examples: `examples/organisms.md`
- Template and page examples: `examples/templates-and-pages.md`
- Framework integration patterns: `examples/framework-integration.md`
- ESLint/import validation: `reference/import-validation.md`
- Anti-pattern checklist: `reference/anti-patterns.md`

## External Sources

- Atomic Design methodology: https://atomicdesign.bradfrost.com/chapter-2/
- Design Tokens Community Group specification: https://design-tokens.github.io/community-group/format/
- Pattern Lab pattern library tooling: https://patternlab.io/
- Storybook component workshop: https://storybook.js.org/

## Working Rules

- Start by identifying the component's correct level before writing code.
- Preserve the existing project structure and naming conventions unless the task is explicitly a reorganization.
- Avoid promoting components upward just because they are visually complex; classify by responsibility and dependency direction.
- Keep atoms free of business logic and product data.
- Keep molecules focused on a single interaction or display purpose.
- Keep organisms explicit about the product context they own.
- Prefer small, composable props over leaking parent implementation details downward.
- If enforcing hierarchy, use lint rules instead of relying only on conventions.
