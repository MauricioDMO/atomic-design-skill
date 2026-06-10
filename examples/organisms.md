# Organism Examples

Organisms are standalone sections that can own product context.

## Header

```tsx
import { useId, useState, type ReactNode } from 'react';
import { Button } from '@/components/atoms/Button';
import { NavItem } from '@/components/molecules/NavItem';
import { SearchForm } from '@/components/molecules/SearchForm';

export interface HeaderNavItem {
  id: string;
  label: string;
  href: string;
}

export interface HeaderProps {
  logo: ReactNode;
  navigation: HeaderNavItem[];
  activeNavId?: string;
  onSearch?: (query: string) => void;
  actions?: ReactNode;
}

export function Header({ logo, navigation, activeNavId, onSearch, actions }: HeaderProps) {
  const [mobileOpen, setMobileOpen] = useState(false);
  const mobileNavId = useId();
  const toggleMobileNav = () => setMobileOpen((value) => !value);

  return (
    <header className="flex flex-wrap items-center gap-section border-b border-foreground/10 bg-surface px-section py-4">
      <div className="text-lg font-semibold text-foreground">{logo}</div>

      <nav className="hidden items-center gap-4 md:flex" aria-label="Main navigation">
        {navigation.map((item) => (
          <NavItem key={item.id} {...item} isActive={item.id === activeNavId} />
        ))}
      </nav>

      {onSearch ? <SearchForm onSubmit={onSearch} className="ml-auto" /> : null}
      {actions}

      <Button
        className="md:hidden"
        aria-controls={mobileNavId}
        aria-expanded={mobileOpen}
        onClick={toggleMobileNav}
      >
        Menu
      </Button>

      {mobileOpen ? (
        <nav id={mobileNavId} className="grid basis-full gap-2 md:hidden" aria-label="Mobile navigation">
          {navigation.map((item) => (
            <NavItem key={item.id} {...item} isActive={item.id === activeNavId} />
          ))}
        </nav>
      ) : null}
    </header>
  );
}
```

## ProductCard

```tsx
import { Button } from '@/components/atoms/Button';
import { Text } from '@/components/atoms/Text';

export interface ProductCardProduct {
  id: string;
  name: string;
  price: string;
  imageUrl: string;
  imageAlt?: string;
}

export interface ProductCardProps {
  product: ProductCardProduct;
  onAddToCart: (productId: string) => void;
}

export function ProductCard({ product, onAddToCart }: ProductCardProps) {
  return (
    <article className="overflow-hidden rounded-card bg-surface shadow-card">
      <img
        className="aspect-square w-full object-cover"
        src={product.imageUrl}
        alt={product.imageAlt ?? product.name}
      />
      <div className="grid gap-3 p-section">
        <Text as="h3" className="font-semibold text-foreground">
          {product.name}
        </Text>
        <Text className="text-foreground/70">{product.price}</Text>
        <Button onClick={() => onAddToCart(product.id)}>Add to cart</Button>
      </div>
    </article>
  );
}
```

## Rules

- Organisms may know about domain objects.
- Organisms should still expose clear props and callbacks.
- Avoid making organisms so generic that their product purpose disappears.
- Avoid organisms importing templates or pages.
- A card can be a molecule when it only presents generic content; it becomes an organism when it owns domain context such as product shape, cart actions, analytics, pricing, or inventory.
- Prefer slots such as `actions` for volatile UI regions so the organism owns structure without hard-coding every product workflow.
- Export domain shapes used in props so pages and tests can reuse the same contract.
- Use generated IDs for ARIA relationships when an organism can appear more than once on the same page.

## See Also

- Classification notes: `../concepts/fundamentals.md`
- Same-level organism imports: `../concepts/composition-rules.md`
- Templates that arrange organisms: `templates-and-pages.md`
- Generic organism anti-patterns: `../reference/anti-patterns.md`
