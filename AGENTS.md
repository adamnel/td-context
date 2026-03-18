# Teradata Design System

> Framework-agnostic design system providing tokens, component specs, and AI
> context files for building consistent Teradata product UIs.

You are working with the Teradata design system. Follow these rules strictly.

## Rules

- Use only design tokens from `tokens/semantic.tokens.json` or the generated `tokens.css`. Never hardcode color, spacing, typography, radius, or shadow values.
- Use components from `specs/components/` before building custom UI. Check the spec's "When to use" and "When NOT to use" sections.
- Component names describe function, not appearance. `StatusAlert` not `RedBanner`. `DataTable` not `StripedGrid`.
- Use variant props for visual differences (`<Button variant="destructive">`) instead of creating new components.
- Slot and prop names describe purpose, not implementation: `leadingIcon` not `arrowLeft`.
- All interactive components must meet WCAG 2.1 AA: keyboard navigation, focus management, ARIA attributes, 4.5:1 contrast ratio for text.
- When composing layouts, use spacing tokens (`space-xs` through `space-2xl`) for all gaps, padding, and margins.
- When choosing colors, always use semantic tokens (`color-text-default`, `color-surface-raised`) — never palette tokens (`palette-blue-500`) in component code. Palette tokens are for token definitions only.

## Token Naming

Tokens follow `{category}-{role}-{modifier}` naming:

| Category | Pattern | Examples |
|---|---|---|
| Color | `color-{target}-{role}` | `color-text-default`, `color-surface-raised`, `color-border-accent` |
| Space | `space-{size}` | `space-xs`, `space-sm`, `space-md`, `space-lg`, `space-xl` |
| Font size | `font-size-{size}` | `font-size-sm`, `font-size-base`, `font-size-lg` |
| Font weight | `font-weight-{name}` | `font-weight-normal`, `font-weight-medium`, `font-weight-bold` |
| Radius | `radius-{size}` | `radius-sm`, `radius-md`, `radius-lg`, `radius-full` |
| Shadow | `shadow-{size}` | `shadow-sm`, `shadow-md`, `shadow-lg` |

### Color roles

**Text:** `default`, `muted`, `subtle`, `accent`, `destructive`, `success`, `warning`, `inverse`
**Surface:** `default`, `raised`, `overlay`, `sunken`, `accent`, `destructive`, `success`, `warning`
**Border:** `default`, `muted`, `accent`, `destructive`, `success`, `warning`, `focus`

### Modifier vocabulary

These modifiers are reused across categories. Learn them once:

| Modifier | Meaning |
|---|---|
| `default` | Standard use case |
| `muted` | De-emphasized, secondary |
| `subtle` | Barely visible, tertiary |
| `accent` | Brand emphasis, primary action |
| `destructive` | Dangerous or irreversible action |
| `success` | Positive outcome or confirmation |
| `warning` | Caution, needs attention |
| `inverse` | For use on dark/contrasting surfaces |

## File Structure

```
tokens/
  palette.tokens.json        # Color scales, raw values (W3C DTCG format)
  semantic.tokens.json       # Semantic roles — aliases to palette (DTCG)
  component.tokens.json      # Component-specific bindings (DTCG)
tokens.css                   # Generated CSS custom properties (closed set)
specs/
  foundations/               # Color, spacing, typography, elevation, radius
  components/                # One file per component (8-section template)
  patterns/                  # Composed layouts (form, data view, settings)
core.yaml                   # Machine-readable component definitions
registry.json               # shadcn/ui-compatible registry manifest
```

## Reading Specs

Each component spec in `specs/components/` follows this structure:

1. **Metadata** — name, category, status
2. **Overview** — when to use, when NOT to use
3. **Anatomy** — named parts of the component
4. **Tokens used** — which design tokens this component references
5. **Props / API** — prop names, types, defaults
6. **States** — default, hover, active, focus, disabled, error
7. **Code example** — working snippet
8. **Cross-references** — related components

Always read the relevant spec before generating or modifying a component.

## Do's and Don'ts

**Do:**
- Reference `specs/components/{name}.md` before writing component code
- Use semantic color tokens for all color values
- Use spacing tokens for all whitespace
- Compose from existing components before creating new ones
- Follow the prop naming conventions in the spec

**Don't:**
- Use palette tokens (`palette-blue-500`) in component or application code
- Hardcode hex colors, pixel values, or magic numbers
- Create wrapper components that only rename existing ones
- Override component tokens inline — extend via the theming system
- Use `!important`
