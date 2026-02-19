# Theme Components

> Source: `src/components/theme/`
> Built on [next-themes](https://github.com/pacocoursey/next-themes). Theme state persists to `localStorage`.

---

## ThemeProvider

**Source:** `src/components/theme/provider.tsx`

Wraps your app and provides light/dark/system theme management. Must be the outermost wrapper. Sets a `dark` class on `<html>` when dark mode is active — Tailwind's `dark:` prefix responds to this.

```tsx
// src/main.tsx or src/App.tsx
import { ThemeProvider } from '@/components';

<ThemeProvider defaultTheme="system" storageKey="app-theme">
  <App />
</ThemeProvider>
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `defaultTheme` | `'light' \| 'dark' \| 'system'` | `'system'` | Initial theme before user preference is loaded |
| `storageKey` | `string` | `'theme'` | `localStorage` key for persisted theme |
| `children` | `ReactNode` | required | App content |

---

## useTheme

**Source:** `src/components/theme/provider.tsx`

Hook to read and set the current theme. Use anywhere inside `ThemeProvider`.

```tsx
import { useTheme } from '@/components';

const { theme, setTheme } = useTheme();

// theme: 'light' | 'dark' | 'system'
// setTheme: (theme: 'light' | 'dark' | 'system') => void

<button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>
  Toggle
</button>
```

---

## ThemeToggle

**Source:** `src/components/theme/toggle.tsx`

Icon button that cycles through themes. Already included in `NavBar` — only add this separately if you need a standalone toggle elsewhere.

```tsx
import { ThemeToggle } from '@/components';

<ThemeToggle />
```

---

## MultiThemeProvider

**Source:** `src/components/theme/multi-provider.tsx`

Extends `ThemeProvider` to support multiple named theme variants beyond just light/dark (e.g., brand palettes, high-contrast modes, seasonal themes).

```tsx
import { MultiThemeProvider, useMultiTheme } from '@/components';

<MultiThemeProvider themes={['default', 'ocean', 'forest']} defaultTheme="default">
  <App />
</MultiThemeProvider>

// Inside a component
const { activeTheme, setTheme, themes } = useMultiTheme();
```

> Read `multi-provider.tsx` for the full interface — the theme variant list and CSS class application logic are defined there.

---

## How Dark Mode Works

1. `ThemeProvider` adds/removes `class="dark"` on `<html>`
2. Tailwind detects this via `darkMode: ["class"]` in `tailwind.config.js`
3. CSS custom properties in `src/index.css` define separate values under `:root` (light) and `.dark`
4. Components use Tailwind's `dark:` variant or CSS vars — both respond automatically

To add a new themeable color:

```css
/* src/index.css */
:root { --my-color: 210 40% 96%; }
.dark { --my-color: 217 33% 17%; }
```

```js
// tailwind.config.js
colors: {
  'my-color': 'hsl(var(--my-color))',
}
```
