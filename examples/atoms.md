# Atom Examples

Atoms are the smallest meaningful UI components.

## Button

```tsx
import type { ButtonHTMLAttributes, ReactNode } from 'react';
import { cn } from '@/lib/cn';

const buttonVariants = {
  primary: 'bg-primary-600 text-surface hover:bg-primary-700',
  secondary: 'border border-foreground/15 bg-surface text-foreground hover:bg-surface-muted',
  danger: 'bg-danger text-surface hover:bg-danger/90',
} as const;

const buttonSizes = {
  sm: 'h-8 px-3 text-sm',
  md: 'h-10 px-4 text-sm',
  lg: 'h-12 px-5 text-base',
} as const;

const buttonBaseClasses = 'inline-flex items-center justify-center gap-2 rounded-control font-medium transition-colors focus-ring disabled:pointer-events-none disabled:opacity-50';

export type ButtonVariant = keyof typeof buttonVariants;
export type ButtonSize = keyof typeof buttonSizes;

export interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  isLoading?: boolean;
  loadingLabel?: string;
  leftIcon?: ReactNode;
  rightIcon?: ReactNode;
}

export function Button({
  variant = 'primary',
  size = 'md',
  isLoading = false,
  loadingLabel = 'Loading',
  leftIcon,
  rightIcon,
  disabled,
  children,
  className,
  type = 'button',
  'aria-label': ariaLabel,
  ...props
}: ButtonProps) {
  const accessibleLabel = isLoading
    ? [loadingLabel, ariaLabel ?? (typeof children === 'string' ? children : undefined)]
        .filter(Boolean)
        .join(', ')
    : ariaLabel;

  return (
    <button
      type={type}
      className={cn(buttonBaseClasses, buttonVariants[variant], buttonSizes[size], className)}
      disabled={disabled || isLoading}
      aria-busy={isLoading || undefined}
      aria-label={accessibleLabel}
      {...props}
    >
      {isLoading ? <span aria-hidden="true">...</span> : leftIcon}
      <span>{children}</span>
      {rightIcon}
    </button>
  );
}
```

## Input

```tsx
import type { InputHTMLAttributes } from 'react';
import { cn } from '@/lib/cn';

export interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  hasError?: boolean;
}

export function Input({
  hasError = false,
  className,
  ...props
}: InputProps) {
  return (
    <input
      className={cn(
        'h-10 w-full rounded-control border bg-surface px-field text-foreground placeholder:text-foreground/50 focus-ring',
        hasError ? 'border-danger text-danger' : 'border-foreground/15',
        className,
      )}
      aria-invalid={hasError || undefined}
      {...props}
    />
  );
}
```

## Rules

- Atoms may consume quarks for styling.
- Atoms should not import molecules, organisms, templates, or pages.
- Atoms should be accessible by default.
- Atoms should avoid domain-specific business logic.
- When accepting `className`, prefer a project helper such as `cn()` backed by `clsx` and `tailwind-merge` so consumers can extend or override utilities safely.
- Derive variant prop types from `as const` maps when possible so styles and TypeScript contracts stay in sync.
- Document whether icon props are decorative or require an accessible label.
- When an atom exposes a loading state, keep it disabled, mark it busy, and preserve enough label context for assistive technology.
- Use `type="button"` by default so buttons do not submit parent forms unless `type="submit"` is passed explicitly.

## See Also

- Core responsibilities: `../concepts/fundamentals.md`
- Import boundaries: `../concepts/composition-rules.md`
- Molecules composed from atoms: `molecules.md`
- Business logic anti-patterns: `../reference/anti-patterns.md`
