# Templates And Pages

Templates define structure. Pages bind real content and data.

## Template

```tsx
import type { ReactNode } from 'react';

export interface MainLayoutProps {
  header?: ReactNode;
  footer?: ReactNode;
  children: ReactNode;
  sidebar?: ReactNode;
  sidebarLabel?: string;
}

export function MainLayout({
  header,
  footer,
  children,
  sidebar,
  sidebarLabel,
}: MainLayoutProps) {
  const sidebarContent = sidebarLabel ? (
    <aside aria-label={sidebarLabel} className="rounded-card bg-surface p-section shadow-card">
      {sidebar}
    </aside>
  ) : (
    <div className="rounded-card bg-surface p-section shadow-card">
      {sidebar}
    </div>
  );

  return (
    <div className="min-h-dvh bg-surface-muted text-foreground">
      {header}
      <main className="mx-auto grid w-full max-w-7xl gap-section px-section py-8 lg:grid-cols-[16rem_1fr]">
        {sidebar ? sidebarContent : null}
        <div className="rounded-card bg-surface p-section shadow-card">
          {children}
        </div>
      </main>
      {footer}
    </div>
  );
}
```

## Page

```tsx
import type { ComponentProps } from 'react';
import { MainLayout } from '@/components/templates/MainLayout';
import { Header } from '@/components/organisms/Header';
import { Footer } from '@/components/organisms/Footer';
import { ProductGrid } from '@/components/organisms/ProductGrid';

export interface HomePageProps {
  headerProps: ComponentProps<typeof Header>;
  footerProps: ComponentProps<typeof Footer>;
  products: ComponentProps<typeof ProductGrid>['products'];
}

export function HomePage({ products, headerProps, footerProps }: HomePageProps) {
  return (
    <MainLayout
      header={<Header {...headerProps} />}
      footer={<Footer {...footerProps} />}
    >
      <ProductGrid products={products} />
    </MainLayout>
  );
}
```

## Rules

- Templates should use placeholder content, slots, or layout props.
- Pages should use real content and representative data.
- Keep route, fetch, and mutation concerns in pages or app-level containers.
- Use pages to discover whether templates and organisms work with real content.
- Prefer `ReactNode` slots in templates when the layout should not be coupled to one organism's prop contract.
- Use semantic landmarks only when you can provide an accessible name; otherwise prefer neutral wrappers.

## See Also

- Template and page responsibilities: `../concepts/fundamentals.md`
- Page-level import boundaries: `../concepts/composition-rules.md`
- Routing framework conventions: `framework-integration.md`
- Template data-fetching anti-patterns: `../reference/anti-patterns.md`
