# Chtholly UI — Component Index

> React + TypeScript UI library built for AI agents. Industry-agnostic, mobile-first, fully typed.
> **When in doubt, read the source.** Every component has detailed `AGENT INSTRUCTION` comments at the top.

---

## Start Here

```
src/components/index.ts   ← all exports in one place
src/types/base.ts         ← core type system (read this early)
src/App.tsx               ← live wiring of all components
```

The library is built around **one core idea**: generic base types (`BaseItem`, `BaseFlowData`) that you extend for your domain. Components consume these types and adapt visually to whatever data you pass.

---

## Components

### Layout  →  [`docs/components/layout.md`](./components/layout.md)

| Component | Source | Description |
|-----------|--------|-------------|
| `NavBar` | `src/components/layout/NavBar.tsx` | Top navigation. Accepts brand name, auth state, CTA buttons, theme toggle. Fully prop-driven — no internal routing assumptions. |
| `Logo` | `src/components/layout/Logo.tsx` | Brand logo with name and tagline. Scales between mobile/desktop. |
| `NavMenu` | `src/components/layout/NavMenu.tsx` | Desktop horizontal nav links via Radix `NavigationMenu`. Hidden on mobile. |
| `UserNav` | `src/components/layout/UserNav.tsx` | Avatar dropdown for authenticated users. Shows name, email, logout. |
| `Footer` | `src/components/layout/Footer.tsx` | Site footer. Replace placeholder links with your own. |
| `LandingPage` | `src/components/layout/LandingPage.tsx` | Hero section with headline, subtext, and CTA buttons. Entry point for unauthenticated visitors. |

---

### Features  →  [`docs/components/features.md`](./components/features.md)

| Component | Source | Description |
|-----------|--------|-------------|
| `ItemGrid` | `src/components/features/ItemGrid.tsx` | Responsive 1→2→3 column grid of `BaseItem` cards. Clicking a card opens `PersonalizationWizard`. Replace `BaseItem` with your domain type. |
| `PersonalizationWizard` | `src/components/features/wizard/PersonalizationWizard.tsx` | 5-step modal wizard (Goal → Context → Customize → Preferences → Review). Framer Motion animated. Steps are swappable. |

**Wizard steps** (each is an independent component):

| Step | Source | Required |
|------|--------|----------|
| `GoalStep` | `src/components/features/wizard/steps/GoalStep.tsx` | Yes |
| `ContextStep` | `src/components/features/wizard/steps/ContextStep.tsx` | No (skippable) |
| `CustomizationStep` | `src/components/features/wizard/steps/CustomizationStep.tsx` | Yes |
| `PreferencesStep` | `src/components/features/wizard/steps/PreferencesStep.tsx` | No (skippable) |
| `ReviewStep` | `src/components/features/wizard/steps/ReviewStep.tsx` | Yes (final) |

---

### Gallery  →  [`docs/components/gallery.md`](./components/gallery.md)

| Component | Source | Description |
|-----------|--------|-------------|
| `PhotoGrid` | `src/components/features/gallery/PhotoGrid.tsx` | Masonry photo gallery with category/location/camera filters. Uses `PhotoItem` type. Swap for any media-heavy use case. |
| `PhotoHero` | `src/components/features/gallery/PhotoHero.tsx` | Full-width hero with parallax scroll, animated text, and featured photo. |

---

### Auth  →  [`docs/components/auth.md`](./components/auth.md)

| Component | Source | Description |
|-----------|--------|-------------|
| `LoginForm` | `src/components/auth/LoginForm.tsx` | Email/password + Apple/Google social login. Toggle sections independently via props. Drop-in ready; wire `onSubmit` to your auth service. |

---

### Theme  →  [`docs/components/theme.md`](./components/theme.md)

| Component | Source | Description |
|-----------|--------|-------------|
| `ThemeProvider` | `src/components/theme/provider.tsx` | Wraps the app. Manages `light`/`dark`/`system` via `next-themes`. Persists to `localStorage`. |
| `MultiThemeProvider` | `src/components/theme/multi-provider.tsx` | Extends `ThemeProvider` for multiple named theme variants beyond light/dark. |
| `ThemeToggle` | `src/components/theme/toggle.tsx` | Icon button that cycles themes. Already embedded in `NavBar`. |
| `useTheme` | `src/components/theme/provider.tsx` | Hook — returns `{ theme, setTheme }`. |
| `useMultiTheme` | `src/components/theme/multi-provider.tsx` | Hook — returns active theme variant and setter. |

---

### UI Primitives  →  [`docs/components/ui.md`](./components/ui.md)

Thin wrappers over [shadcn/ui](https://ui.shadcn.com) + Radix UI. All accept `className` for overrides.

| Component | Source | Key Exports |
|-----------|--------|-------------|
| `Button` | `src/components/ui/button.tsx` | `Button` — variants: `default`, `outline`, `ghost`, `destructive` |
| `Card` | `src/components/ui/card.tsx` | `Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardContent` |
| `Badge` | `src/components/ui/badge.tsx` | `Badge` — variants: `default`, `secondary`, `outline`, `destructive` |
| `Input` | `src/components/ui/input.tsx` | `Input` |
| `Label` | `src/components/ui/label.tsx` | `Label` |
| `Textarea` | `src/components/ui/textarea.tsx` | `Textarea` |
| `Avatar` | `src/components/ui/avatar.tsx` | `Avatar`, `AvatarImage`, `AvatarFallback` |
| `Progress` | `src/components/ui/progress.tsx` | `Progress` — used in wizard header |
| `Tabs` | `src/components/ui/tabs.tsx` | `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent` |
| `NavigationMenu` | `src/components/ui/navigation-menu.tsx` | `NavigationMenu`, `NavigationMenuList`, `NavigationMenuItem`, `NavigationMenuTrigger`, `NavigationMenuContent`, `NavigationMenuLink` |
| `DropdownMenu` | `src/components/ui/dropdown-menu.tsx` | `DropdownMenu`, `DropdownMenuTrigger`, `DropdownMenuContent`, `DropdownMenuItem` |

---

## Data & Types

### Type System  →  [`docs/data/types.md`](./data/types.md)

| Type | Source | Description |
|------|--------|-------------|
| `BaseItem` | `src/types/base.ts` | Generic entity. Extend this for every domain object (Product, Course, Service…). |
| `BaseFlowData` | `src/types/base.ts` | Wizard form data. Extend for domain-specific flows (PhotoBookingData, etc). |
| `GeneratedResult` | `src/types/base.ts` | Output/result from a completed wizard flow. |
| `FlowStep` | `src/types/base.ts` | Step configuration for multi-step flows. |
| `UserPreferences` | `src/types/base.ts` | Tracks selected items and completed flows. |
| `PhotoItem` | `src/types/photography.ts` | `BaseItem` extended with image URL, camera info, location, shoot details. |
| `PhotoBookingData` | `src/types/photography.ts` | `BaseFlowData` extended for photography booking. |
| `PhotoGallery` | `src/types/photography.ts` | Collection of `PhotoItem`s with cover photo and metadata. |
| `PhotoFilters` | `src/types/photography.ts` | Filter state for `PhotoGrid` (categories, tags, camera brands, date range). |
| `CameraInfo` | `src/types/photography.ts` | Brand, model, lens, aperture, shutter, ISO, focal length. |
| `LocationInfo` | `src/types/photography.ts` | City, country, venue, coordinates. |

### Sample Data & Helpers  →  [`docs/data/helpers.md`](./data/helpers.md)

| Export | Source | Description |
|--------|--------|-------------|
| `sampleItems` | `src/data/sampleItems.ts` | 9 `BaseItem` objects across productivity/wellness/business/health/learning categories. |
| `samplePhotos` | `src/data/samplePhotos.ts` | 20+ `PhotoItem` objects (wedding, portrait, landscape) with realistic camera/location metadata. |
| `getCategoryInfo(category)` | `src/data/sampleItems.ts` | Returns `{ icon, color }` for a category string. Used by `ItemGrid`. |
| `getPopularItems()` | `src/data/sampleItems.ts` | Filters `sampleItems` by `isPopular === true`. |
| `getFeaturedItems()` | `src/data/sampleItems.ts` | Filters `sampleItems` by `isFeatured === true`. |
| `getItemsByCategory(cat)` | `src/data/sampleItems.ts` | Returns items matching the given category string. |
| `getAllCategories()` | `src/data/sampleItems.ts` | Returns unique category strings from `sampleItems`. |
| `searchItems(query)` | `src/data/sampleItems.ts` | Full-text search across name, description, tags, and coreThemes. |

---

## Patterns

### Adapting for a New Industry  →  [`docs/patterns/adapting.md`](./patterns/adapting.md)

The four-step playbook for pointing this library at any domain:

1. Extend `BaseItem` with domain fields → new type in `src/types/`
2. Create sample data implementing that type → new file in `src/data/`
3. Pass your data to existing components (`ItemGrid`, `PhotoGrid`, etc.)
4. Swap wizard step components for domain-specific ones

### Styling & Theming  →  [`docs/patterns/styling.md`](./patterns/styling.md)

- CSS custom properties live in `src/index.css` (colors, radius, chart palette)
- Tailwind config at `tailwind.config.js` — custom colors reference those CSS vars
- Dark mode is class-based (`dark:` prefix). `ThemeProvider` sets the class on `<html>`
- Custom utilities: `.scrollbar-hide`, `.animate-fadeIn`, `.animate-slideInUp`, `.touch-manipulation`

### Composing Components  →  [`docs/patterns/composition.md`](./patterns/composition.md)

Standard page structure:

```tsx
<ThemeProvider>
  <NavBar brandName="..." isAuthenticated={...} />
  <main>
    <LandingPage />          {/* or your page content */}
    <ItemGrid items={...} />
  </main>
  <Footer />
</ThemeProvider>
```

`ItemGrid` + `PersonalizationWizard` are pre-wired — selecting a card auto-opens the wizard.

---

## Key Files at a Glance

```
src/
  components/
    index.ts                          ← single import surface
    layout/                           ← NavBar, Logo, NavMenu, UserNav, Footer, LandingPage
    features/
      ItemGrid.tsx                    ← grid + card + wizard trigger
      wizard/
        PersonalizationWizard.tsx     ← modal, progress, step router
        steps/                        ← GoalStep ContextStep CustomizationStep PreferencesStep ReviewStep
    gallery/
      PhotoGrid.tsx                   ← masonry + filters
      PhotoHero.tsx                   ← hero + parallax
    auth/
      LoginForm.tsx                   ← social + email/password
    theme/
      provider.tsx                    ← ThemeProvider + useTheme
      multi-provider.tsx              ← MultiThemeProvider + useMultiTheme
      toggle.tsx                      ← ThemeToggle button
    ui/                               ← 11 shadcn/ui primitives
  types/
    base.ts                           ← BaseItem BaseFlowData GeneratedResult FlowStep UserPreferences
    photography.ts                    ← PhotoItem PhotoBookingData PhotoGallery PhotoFilters
  data/
    sampleItems.ts                    ← 9 items + 6 helper functions
    samplePhotos.ts                   ← 20+ photos + metadata
  lib/
    utils.ts                          ← cn() class-merge utility
  utils/
    agentValidation.ts                ← runtime prop validation helpers
  index.css                           ← CSS custom properties + utility classes
  App.tsx                             ← full working example wiring everything together
```

---

## Imports

Everything re-exported from the root barrel:

```ts
import {
  // Layout
  NavBar, Logo, NavMenu, UserNav, Footer, LandingPage,
  // Features
  ItemGrid, PersonalizationWizard,
  // Gallery
  PhotoGrid, PhotoHero,
  // Auth
  LoginForm,
  // Theme
  ThemeProvider, useTheme, MultiThemeProvider, useMultiTheme, ThemeToggle,
  // UI primitives
  Button, Card, CardHeader, CardTitle, CardDescription, CardContent,
  Badge, Input, Label, Textarea, Avatar, AvatarImage, AvatarFallback,
  Progress, Tabs, TabsList, TabsTrigger, TabsContent,
  NavigationMenu, NavigationMenuList, NavigationMenuItem,
  NavigationMenuTrigger, NavigationMenuContent, NavigationMenuLink,
  DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem,
} from '@/components';
```

---

> Source is the ground truth. If a description here conflicts with the code, trust the code.
