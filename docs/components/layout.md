# Layout Components

> Source: `src/components/layout/`
> All layout components are prop-driven with no internal routing assumptions.

---

## NavBar

**Source:** `src/components/layout/NavBar.tsx`

Top-level navigation bar. Handles two states: unauthenticated (two CTA buttons) and authenticated (`UserNav` avatar dropdown). Includes `ThemeToggle` and `NavMenu` on desktop.

```tsx
<NavBar
  brandName="Acme"
  brandTagline="Ship faster"
  isAuthenticated={false}
  primaryButtonText="Get Started"
  primaryButtonTextMobile="Start"
  secondaryButtonText="Sign In"
  secondaryButtonTextMobile="In"
  onPrimaryAction={() => router.push('/signup')}
  onSecondaryAction={() => router.push('/login')}
/>

// Authenticated state — renders UserNav instead of buttons
<NavBar
  isAuthenticated={true}
  userName="Jane Doe"
  userEmail="jane@example.com"
  userInitials="JD"
  userAvatar="/avatars/jane.jpg"
  onLogout={handleLogout}
/>
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `brandName` | `string` | `"YourBrand"` | Brand name shown in logo |
| `brandTagline` | `string` | `"Your Tagline"` | Tagline shown below brand name |
| `isAuthenticated` | `boolean` | `false` | Switches between CTA buttons and `UserNav` |
| `primaryButtonText` | `string` | `"Get Started"` | Desktop primary CTA text |
| `primaryButtonTextMobile` | `string` | `"Start"` | Mobile primary CTA text |
| `secondaryButtonText` | `string` | `"Sign In"` | Desktop secondary CTA text |
| `secondaryButtonTextMobile` | `string` | `"Sign In"` | Mobile secondary CTA text |
| `onPrimaryAction` | `() => void` | — | Primary CTA click handler |
| `onSecondaryAction` | `() => void` | — | Secondary CTA click handler |
| `userName` | `string` | — | Authenticated user's display name |
| `userEmail` | `string` | — | Authenticated user's email |
| `userAvatar` | `string` | — | URL to user avatar image |
| `userInitials` | `string` | — | Fallback initials for avatar |
| `onLogout` | `() => void` | — | Logout handler |

**Responsive behavior:** Full nav on desktop (`md:` breakpoint up). On mobile, `NavMenu` is hidden; only logo, theme toggle, and CTA buttons remain visible.

---

## Logo

**Source:** `src/components/layout/Logo.tsx`

Renders the brand name and tagline. Used inside `NavBar` — rarely needed standalone.

```tsx
<Logo brandName="Acme" tagline="Ship faster" />
```

---

## NavMenu

**Source:** `src/components/layout/NavMenu.tsx`

Desktop horizontal navigation using Radix `NavigationMenu`. Hidden on mobile (controlled by `NavBar`). Edit this file to add/remove navigation links.

> Read the source to see how items are structured — it uses `NavigationMenuItem` and `NavigationMenuLink`.

---

## UserNav

**Source:** `src/components/layout/UserNav.tsx`

Avatar button that opens a `DropdownMenu` with the user's name, email, and a logout option. Only rendered by `NavBar` when `isAuthenticated={true}`.

```tsx
<UserNav
  userName="Jane Doe"
  userEmail="jane@example.com"
  userInitials="JD"
  userAvatar="/avatars/jane.jpg"
  onLogout={handleLogout}
/>
```

---

## Footer

**Source:** `src/components/layout/Footer.tsx`

Site footer with placeholder links. Edit directly to add your own navigation sections, social links, and legal text.

```tsx
<Footer />
```

---

## LandingPage

**Source:** `src/components/layout/LandingPage.tsx`

Hero section for unauthenticated visitors. Contains headline, subheadline, feature highlights, and two CTA buttons. Typically rendered as the first page content below `NavBar`.

```tsx
<LandingPage
  headline="Build anything, fast"
  subheadline="AI-ready components for any industry"
  onPrimaryAction={() => router.push('/signup')}
  onSecondaryAction={() => router.push('/demo')}
/>
```

> Check the source for the full props interface — it accepts customizable feature bullet points and CTA labels.

---

## Typical Page Structure

```tsx
<ThemeProvider defaultTheme="system" storageKey="app-theme">
  <div className="min-h-screen flex flex-col">
    <NavBar brandName="Acme" onPrimaryAction={...} />
    <main className="flex-1">
      <LandingPage />
    </main>
    <Footer />
  </div>
</ThemeProvider>
```
