# Fundamentals

Atomic Design is Brad Frost's methodology for building scalable design systems by composing smaller UI pieces into larger ones. This plugin extends the original five-stage model with **quarks**, a level below atoms for design tokens.

The original model has atoms, molecules, organisms, templates, and pages. Quarks are an implementation convention for primitive design values such as color, spacing, typography, shadows, radii, breakpoints, and motion tokens.

Atomic Design is not a strictly linear process. Use pages and templates to test whether lower-level components hold up with real content, then refine atoms, molecules, and organisms as needed.

## Stages

- **Quarks** define the design language as reusable values.
- **Atoms** implement the smallest meaningful UI controls and displays.
- **Molecules** combine atoms into a focused functional unit.
- **Organisms** combine molecules and atoms into a standalone section.
- **Templates** arrange sections into content-agnostic layouts.
- **Pages** apply real content, routing, data, and state to templates.

## Responsibilities

| Level | Responsibility | Examples |
| --- | --- | --- |
| Quarks | Primitive design values | colors, spacing, font sizes, shadows |
| Atoms | Base UI elements | Button, Input, Label, Icon |
| Molecules | Focused component groups | FormField, SearchForm, NavItem |
| Organisms | Complete UI sections | Header, Footer, ProductCard |
| Templates | Layout skeletons | DashboardLayout, MarketingLayout |
| Pages | Real product screens | HomePage, ProductDetailPage |

## Classification Notes

- Classify by responsibility and dependency direction, not visual size.
- A simple `ProductCard` can be a molecule when it only presents generic content.
- A `ProductCard` is usually an organism when it knows product shape, pricing, inventory, analytics, cart actions, or other product context.
- A layout wrapper is usually a template when its primary job is arranging sections and slots.

## Design Principles

- Compose upward from stable primitives.
- Keep dependencies flowing downward.
- Keep each level honest about its responsibility.
- Prefer explicit component contracts over implicit coupling.
- Validate the hierarchy with tooling where possible.

## Props Flow

- Atoms receive primitive props, visual variants, ARIA attributes, and callbacks.
- Molecules coordinate atom props for one purpose.
- Organisms receive domain objects, product state, and section-level callbacks.
- Templates receive slots, layout configuration, and section props.
- Pages load data, bind routes, and pass real content into templates.

## Foundational Sources

- Brad Frost's Atomic Design methodology: https://atomicdesign.bradfrost.com/chapter-2/
- Design Tokens Community Group format: https://design-tokens.github.io/community-group/format/

## See Also

- Composition and dependency boundaries: `composition-rules.md`
- Naming and file structure: `naming-and-structure.md`
- Concrete examples: `../examples/atoms.md`, `../examples/molecules.md`, `../examples/organisms.md`, `../examples/templates-and-pages.md`
- Common mistakes: `../reference/anti-patterns.md`
