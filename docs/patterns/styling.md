# Styling & Theming

> Source: `src/index.css`, `tailwind.config.js`
> Tailwind CSS + CSS custom properties. Dark mode via class strategy.

---

## Architecture

```
tailwind.config.js        ← references CSS vars for all custom colors
src/index.css             ← defines CSS vars in :root (light) and .dark
src/components/theme/     ← ThemeProvider toggles .dark on <html>
```

All color tokens are CSS custom properties. Tailwind resolves them at runtime, so dark mode switching requires no page reload and no class re-compilation.

---

## CSS Custom Properties (`src/index.css`)

**Light mode (`:root`):**

```css
--background: 0 0% 100%;
--foreground: 222.2 84% 4.9%;
--primary: 221.2 83.2% 53.3%;      /* blue-600 equivalent */
--primary-foreground: 210 40% 98%;
--secondary: 210 40% 96.1%;
--secondary-foreground: 222.2 47.4% 11.2%;
--muted: 210 40% 96.1%;
--muted-foreground: 215.4 16.3% 46.9%;
--accent: 210 40% 96.1%;
--destructive: 0 84.2% 60.2%;
--border: 214.3 31.8% 91.4%;
--input: 214.3 31.8% 91.4%;
--ring: 221.2 83.2% 53.3%;
--radius: 0.5rem;

/* Chart colors */
--chart-1: 221.2 83.2% 53.3%;
--chart-2: 212 95% 68%;
--chart-3: 216 92% 60%;
--chart-4: 210 98% 78%;
--chart-5: 212 97% 87%;
```

**Dark mode (`.dark`):** Override any or all of the above.

**To add a new design token:**

```css
/* src/index.css */
:root  { --brand-gold: 45 93% 47%; }
.dark  { --brand-gold: 45 80% 55%; }
```

```js
// tailwind.config.js
extend: {
  colors: {
    'brand-gold': 'hsl(var(--brand-gold))',
  }
}
```

Then use `text-brand-gold`, `bg-brand-gold`, etc. in components.

---

## Tailwind Config (`tailwind.config.js`)

Key settings:

```js
module.exports = {
  darkMode: ["class"],              // .dark class on <html>
  content: ["./index.html", "./src/**/*.{ts,tsx,js,jsx}"],
  theme: {
    extend: {
      colors: {
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        // ... all other tokens
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": { from: { height: 0 }, to: { height: "var(--radix-accordion-content-height)" } },
        "accordion-up": { from: { height: "var(--radix-accordion-content-height)" }, to: { height: 0 } },
        "float": { "0%, 100%": { transform: "translateY(0px)" }, "50%": { transform: "translateY(-10px)" } },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
        "float": "float 5s ease-in-out infinite",
      },
    },
  },
};
```

---

## Custom Utility Classes (`src/index.css`)

| Class | Effect |
|-------|--------|
| `.scrollbar-hide` | Hides scrollbar (cross-browser) |
| `.line-clamp-2` | Truncates text to 2 lines with ellipsis |
| `.touch-manipulation` | Optimizes touch event handling on mobile |
| `.smooth-scroll` | `scroll-behavior: smooth` |
| `.no-overflow-x` | `overflow-x: hidden` |
| `.animate-fadeIn` | Fade in from opacity 0 → 1 |
| `.animate-slideInLeft` | Slide in from left |
| `.animate-slideInRight` | Slide in from right |
| `.animate-slideInUp` | Slide in from below |

---

## Framer Motion Animations

Used in `PersonalizationWizard` (step transitions) and `PhotoHero` (parallax + entrance).

**Step transition pattern (in `PersonalizationWizard.tsx`):**

```tsx
<AnimatePresence mode="wait">
  <motion.div
    key={currentStep}
    initial={{ opacity: 0, x: 20 }}
    animate={{ opacity: 1, x: 0 }}
    exit={{ opacity: 0, x: -20 }}
    transition={{ duration: 0.2 }}
  >
    {renderStepContent()}
  </motion.div>
</AnimatePresence>
```

**Parallax pattern (in `PhotoHero.tsx`):**

```tsx
const { scrollY } = useScroll();
const y = useTransform(scrollY, [0, 500], [0, 150]);

<motion.div style={{ y }} className="absolute inset-0">
  <img src={photo.imageUrl} />
</motion.div>
```

---

## Responsive Breakpoints

Tailwind defaults (mobile-first):

| Prefix | Min Width | Common Use |
|--------|-----------|------------|
| (none) | 0px | Mobile base styles |
| `sm:` | 640px | Tablet adjustments |
| `md:` | 768px | NavMenu appears |
| `lg:` | 1024px | 3-col grid, wider spacing |
| `xl:` | 1280px | Maximum content width |

**Mobile-first rules in this codebase:**
- Touch targets: minimum `44px` height/width
- Grid: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`
- Typography: `text-base sm:text-lg lg:text-xl`
- Spacing: `p-4 sm:p-6 lg:p-8`
- Hidden on mobile: `hidden md:block` (e.g., `NavMenu`)

---

## Gradient Patterns

The primary action color used throughout the library:

```tsx
// Primary gradient (blue → purple)
className="bg-gradient-to-r from-blue-600 to-purple-600
           hover:from-blue-700 hover:to-purple-700
           shadow-lg hover:shadow-blue-200 dark:hover:shadow-blue-900/50
           transition-all duration-300"

// Used on: NavBar primary button, wizard Complete button, LandingPage CTA
```

To rebrand, replace `blue-600`/`purple-600` with your brand colors throughout, or define a CSS var and reference it.
