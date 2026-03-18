# Design System Context Repo — Handoff

This document provides the full context needed to continue development on this
repo independent of the Obsidian vault where it was originally planned.

## What This Repo Is

A **context-only** repository that defines the Teradata design system's source
of truth: design tokens, component specifications, and AI agent rules. It
contains no framework-specific code — implementation lives in separate repos.

This repo is consumed by:
- **AI coding agents** (Claude Code, Cursor, Copilot, v0, Windsurf) via
  AGENTS.md, llms.txt, and core.yaml
- **Implementation repos** (Covalent/Angular, shadcn/React+Tailwind) via
  token files and Style Dictionary
- **Designers and developers** via specs and token reference

## Architecture

```
Context repo (this)          Implementation repos
─────────────────────        ───────────────────────
palette.tokens.json    ───>  Covalent (Angular)
semantic.tokens.json   ───>    - Style Dictionary build
component.tokens.json  ───>    - Maps tokens to Angular/Material
core.yaml              ───>
AGENTS.md              ───>  shadcn (React + Tailwind)
llms.txt               ───>    - Style Dictionary build
tokens.css             ───>    - shadcn compatibility mapping
specs/                 ───>    - registry.json (shadcn registry)
```

Implementation repos own:
- Framework-specific component code
- shadcn ↔ semantic token mapping (e.g., `--primary` → `--color-surface-accent`)
- Build tooling, bundling, publishing
- `registry.json` for the shadcn repo

## Decisions Made

All decisions were recorded on 2026-03-18 in the vault's Design System Plan
project. Key ones:

### Token naming: `{category}-{role}-{modifier}`
- No system prefix — maximum community portability
- T-shirt sizes for scales (`xs`/`sm`/`md`/`lg`/`xl`/`2xl`)
- `surface` not `background` (Atlassian, MD3, Open Props convergence)
- `default` is always explicit — never a bare name
- Reusable modifier vocabulary: `default`, `muted`, `subtle`, `accent`,
  `destructive`, `success`, `warning`, `inverse`
- Three nesting levels max. Deeper = component token territory.

### Token format: W3C DTCG 2025.10
- `.tokens.json` files using `$value`, `$type`, `$description`
- Alias syntax (`{palette.blue.500}`) for semantic → palette references
- Style Dictionary v4 as the build tool for all platform outputs

### Token tiers
- **Palette** (`palette.tokens.json`): Raw color scales. Public. Referenced
  by semantic tokens via aliases. Should not be used directly in component or
  application code.
- **Semantic** (`semantic.tokens.json`): The developer API. Color roles
  (text, surface, border), spacing, typography, radius, shadow. All component
  and application code uses these.
- **Component** (`component.tokens.json`): Optional overrides per component.
  Not yet populated — add as needed when component-level theming is required.

### Component specs: core.yaml (Components as Data)
- Nathan Curtis "Components as Data" pattern
- Machine-readable YAML: anatomy, props, variants, states, token references
- Human-readable markdown specs (`specs/components/*.md`) will parallel this
  using the 8-section template (see below)
- Started with 8 components: Button, DataTable, Dialog, Alert, Card,
  Navigation, CodeSnippet, Tabs

### AI distribution: shadcn/ui registry pattern
- `registry.json` in the shadcn implementation repo (not here)
- Exposes components to v0, Cursor, Windsurf for AI-assisted development

### Font families
- Sans: Inter, system-ui, -apple-system, sans-serif
- Mono: Roboto Mono, monospace

## What Exists Now

| File | Status | Notes |
|---|---|---|
| `AGENTS.md` | Draft complete | Rules, naming convention, do's/don'ts |
| `llms.txt` | Draft complete | Index pointing to all docs (some targets don't exist yet) |
| `core.yaml` | Draft complete | 8 components fully specced |
| `tokens/palette.tokens.json` | Placeholder values | Uses Tailwind defaults — needs real Teradata brand colors |
| `tokens/semantic.tokens.json` | Draft complete | All semantic roles defined, aliasing palette |
| `tokens.css` | Draft complete | Generated CSS custom properties (closed set) |

## What Needs to Be Built Next

### High priority

1. **`specs/components/*.md`** — Human-readable spec files for all 8
   components. Each follows the 8-section template:
   1. Metadata (name, category, status)
   2. Overview (when to use, when NOT to use)
   3. Anatomy (named parts)
   4. Tokens used
   5. Props / API
   6. States (default, hover, active, focus, disabled, error)
   7. Code example (framework-agnostic JSX)
   8. Cross-references (related components)

   Data for all 8 components already exists in `core.yaml` — the markdown
   specs are the human-readable presentation of that same data.

2. **`specs/foundations/*.md`** — Foundation docs: color.md, spacing.md,
   typography.md, elevation.md, radius.md. Document the token scales, usage
   guidance, and do's/don'ts for each category.

3. **`sd.config.json`** — Style Dictionary v4 configuration. Should generate:
   - CSS custom properties (`tokens.css`)
   - Sass variables (for Covalent/Angular consumption)
   - JSON (for JS/TS consumption)
   - Potentially Kotlin/Swift (future mobile)

4. **Map real brand colors** — Replace Tailwind placeholder values in
   `palette.tokens.json` with actual Teradata brand palette. The semantic
   aliases will automatically resolve once palette values are correct.

5. **Dark mode token set** — A parallel set of semantic token values for dark
   mode. Same token names, different resolved values. Can be structured as a
   DTCG token set/mode or a separate file that overrides the light defaults.

### Medium priority

6. **`component.tokens.json`** — Component-specific token overrides. Add as
   components are built and need per-component theming hooks.

7. **`specs/patterns/*.md`** — Composed layout patterns: form-layout.md,
   data-view.md, settings-page.md. These reference multiple components and
   show how they compose together.

8. **`registry.json`** — shadcn-compatible registry manifest. This may
   ultimately live in the shadcn implementation repo, but a stub here could
   define the component metadata that the implementation repo consumes.

9. **Figma Variables API integration** — Automate token sync from this repo
   to Figma. Current workflow is manual Tokens Studio export, which is
   brittle. Target: CI/CD pipeline that pushes palette + semantic tokens to
   Figma Variables on merge.

### Later

10. **CI/CD governance** — DTCG schema validation, ESLint rules enforcing
    token usage, visual regression testing, automated versioning with
    semantic-release + Conventional Commits.

11. **Audit script** — Simple grep/lint for hardcoded hex colors, raw px
    values, and magic numbers in consuming repos. Catches AI agent drift.

## Research References

The following research informed these decisions (stored in the Obsidian vault
at `03-Resources/Design-System/`):

- **Portable, AI-agent-consumable design systems** — Comprehensive synthesis
  of W3C DTCG, MCP delivery, structured specs, Figma integration, governance,
  and real-world implementations. Covers the three-layer encoding
  architecture, registry pattern, and practical implementation roadmap.

- **Design System component information architecture** — shadcn/ui
  recommendation, naming conventions, AGENTS.md examples, alternative
  analysis (DaisyUI, Park UI, Radix, MUI).

- **llms.txt best practices** — Atlassian's approach, Hardik Pandya's
  three-layer method, 8-section component spec template, starter template.

- **CSS and token strategy** — Utility classes, base sheet requirements,
  Covalent reset, framework-specific outputs, AI/LLM enablement track.

Key external sources:
- [W3C DTCG 2025.10 Format](https://www.designtokens.org/tr/2025.10/format/)
- [Style Dictionary v4 DTCG support](https://styledictionary.com/info/dtcg/)
- [shadcn/ui Theming](https://ui.shadcn.com/docs/theming)
- [shadcn/ui Registry](https://ui.shadcn.com/docs/registry)
- [Atlassian llms.txt](https://atlassian.design/llms.txt)
- [Expose Your Design System to LLMs — Hardik Pandya](https://hvpandya.com/llm-design-systems)

## Related Vault Projects

If working from the Obsidian vault, these project files have full context:

- `01-Projects/AI-Context-Layer/Status.md` — owns this repo's scope
- `01-Projects/Design-System-Plan/Status.md` — parent project, all decisions
- `01-Projects/Vibe-Coding-Starter-Kit/Status.md` — shadcn starter kit that
  consumes this repo
- `03-Resources/Design-System/2026 Design System roadmap.md` — timeline
