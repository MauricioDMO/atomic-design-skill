# Molecule Examples

Molecules compose atoms into one focused unit.

## FormField

```tsx
import { useId } from 'react';
import { Input, type InputProps } from '@/components/atoms/Input';
import { Label } from '@/components/atoms/Label';
import { Text } from '@/components/atoms/Text';

type FormFieldInputProps = Omit<InputProps, 'id' | 'name' | 'hasError' | 'aria-describedby' | 'aria-invalid'>;

export interface FormFieldProps extends FormFieldInputProps {
  id?: string;
  label: string;
  name: string;
  helpText?: string;
  error?: string;
  required?: boolean;
}

export function FormField({
  label,
  name,
  helpText,
  error,
  required,
  id,
  ...inputProps
}: FormFieldProps) {
  const generatedId = useId();
  const fieldId = id ?? `${name}-${generatedId}`;
  const helpId = helpText ? `${fieldId}-help` : undefined;
  const errorId = error ? `${fieldId}-error` : undefined;
  const describedBy = [helpId, errorId]
    .filter((value): value is string => Boolean(value))
    .join(' ') || undefined;

  return (
    <div className="grid gap-2">
      <Label htmlFor={fieldId} required={required}>
        {label}
      </Label>
      <Input
        {...inputProps}
        id={fieldId}
        name={name}
        required={required}
        hasError={Boolean(error)}
        aria-describedby={describedBy}
      />
      {helpText && !error ? (
        <Text id={helpId} className="text-sm text-foreground/70">
          {helpText}
        </Text>
      ) : null}
      {error ? (
        <Text id={errorId} className="text-sm text-danger" role="alert">
          {error}
        </Text>
      ) : null}
    </div>
  );
}
```

## SearchForm

```tsx
import { useState, type ComponentPropsWithoutRef } from 'react';
import { Button } from '@/components/atoms/Button';
import { Input, type InputProps } from '@/components/atoms/Input';
import { cn } from '@/lib/cn';

type SearchFormElementProps = Omit<ComponentPropsWithoutRef<'form'>, 'onSubmit'>;
type SearchFormInputProps = Omit<InputProps, 'value' | 'onChange' | 'placeholder'>;

export interface SearchFormProps extends SearchFormElementProps {
  onSubmit: (query: string) => void;
  inputLabel?: string;
  placeholder?: string;
  defaultValue?: string;
  inputProps?: SearchFormInputProps;
  submitLabel?: string;
}

export function SearchForm({
  onSubmit,
  inputLabel = 'Search query',
  placeholder = 'Search...',
  defaultValue = '',
  inputProps,
  submitLabel = 'Search',
  className,
  ...formProps
}: SearchFormProps) {
  const [query, setQuery] = useState(defaultValue);

  return (
    <form
      role="search"
      className={cn('flex gap-2', className)}
      onSubmit={(event) => {
        event.preventDefault();
        onSubmit(query.trim());
      }}
      {...formProps}
    >
      <Input
        {...inputProps}
        aria-label={inputLabel}
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder={placeholder}
      />
      <Button type="submit">{submitLabel}</Button>
    </form>
  );
}
```

## Rules

- Molecules should import atoms, not organisms.
- Molecules should have one clear purpose.
- Molecules can manage limited UI state.
- Avoid embedding product-specific workflows in molecules.
- Keep variant styling as static class maps instead of interpolated Tailwind class names.
- Export molecule prop types and avoid blindly extending atom props when names can collide; prefer `Omit` or nested `inputProps` contracts.
- Do not rely on placeholders as accessible labels; provide a visible label or an `aria-label` when the design omits one.
- Use generated IDs for label and description relationships when a field can appear more than once on the same page.
- Keep visual required indicators and native control requirements in sync.

## See Also

- Core responsibilities: `../concepts/fundamentals.md`
- State placement and imports: `../concepts/composition-rules.md`
- Organisms that consume molecules: `organisms.md`
- Molecule anti-patterns: `../reference/anti-patterns.md`
