# Component Composition

> How components connect and fit together. Read `src/App.tsx` to see the full working example.

---

## Standard App Structure

```tsx
// src/main.tsx
import { ThemeProvider } from '@/components';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <ThemeProvider defaultTheme="system" storageKey="app-theme">
      <App />
    </ThemeProvider>
  </React.StrictMode>
);
```

```tsx
// src/App.tsx — canonical composition example
import { NavBar, LandingPage, ItemGrid, Footer } from '@/components';
import { sampleItems } from '@/data/sampleItems';

export default function App() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);

  return (
    <div className="min-h-screen flex flex-col bg-background text-foreground">
      <NavBar
        brandName="Acme"
        isAuthenticated={isAuthenticated}
        onPrimaryAction={() => setShowLogin(true)}
        onLogout={() => setIsAuthenticated(false)}
      />

      <main className="flex-1">
        {!isAuthenticated
          ? <LandingPage onPrimaryAction={() => setShowLogin(true)} />
          : <ItemGrid items={sampleItems} onFlowComplete={handleComplete} />
        }
      </main>

      <Footer />
    </div>
  );
}
```

---

## Component Dependency Map

```
ThemeProvider                     ← must wrap everything
  └── NavBar
        ├── Logo
        ├── NavMenu               ← desktop only (hidden md:hidden)
        ├── ThemeToggle
        └── UserNav               ← authenticated state only

LandingPage                       ← standalone page content
ItemGrid
  └── ItemCard (internal)
  └── PersonalizationWizard       ← opens on card click (modal overlay)
        ├── GoalStep
        ├── ContextStep
        ├── CustomizationStep
        ├── PreferencesStep
        └── ReviewStep

PhotoHero                         ← standalone hero section
PhotoGrid                         ← standalone gallery

LoginForm                         ← standalone auth card
Footer                            ← standalone footer
```

---

## ItemGrid + PersonalizationWizard

These two are pre-wired — you don't compose them manually. `ItemGrid` manages the selected item state and opens `PersonalizationWizard` when a card is clicked:

```tsx
// This is what happens inside ItemGrid when a card is clicked:
const handleSelectItem = (item: BaseItem) => {
  setSelectedItem(item);
  setShowFlow(true);        // triggers the wizard
  onItemSelect?.(item);     // your callback
};

// Wizard completion flows back through ItemGrid's onFlowComplete prop:
<ItemGrid
  items={items}
  onFlowComplete={(item, flowData) => {
    // item: the BaseItem that was selected
    // flowData: accumulated BaseFlowData from all 5 steps
    saveResult(item, flowData);
  }}
/>
```

If you need to control the wizard independently of `ItemGrid`, import and use `PersonalizationWizard` directly.

---

## Auth Flow Pattern

```tsx
const [showLogin, setShowLogin] = useState(false);
const [isAuthenticated, setIsAuthenticated] = useState(false);

// In your JSX:
<NavBar
  isAuthenticated={isAuthenticated}
  onPrimaryAction={() => setShowLogin(true)}
  onSecondaryAction={() => setShowLogin(true)}
  onLogout={() => setIsAuthenticated(false)}
/>

{showLogin && (
  <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50 p-4">
    <div className="w-full max-w-md">
      <LoginForm
        onSubmit={async (email, password) => {
          await auth.signIn(email, password);
          setIsAuthenticated(true);
          setShowLogin(false);
        }}
        onSocialLogin={(provider) => auth.socialSignIn(provider)}
      />
    </div>
  </div>
)}
```

---

## Gallery + Hero

```tsx
// Photography portfolio page
<div>
  <PhotoHero
    featuredPhoto={samplePhotos.find(p => p.isPortfolioFeatured)}
    photographerName="Jane Doe"
    tagline="Wedding & Portrait Photography"
    onBookSession={() => setShowBooking(true)}
    onViewPortfolio={() => galleryRef.current?.scrollIntoView()}
  />

  <section ref={galleryRef} className="py-16 px-4">
    <PhotoGrid photos={samplePhotos} />
  </section>
</div>
```

---

## Data Flow Pattern

```
User action (click card)
  → ItemGrid.handleSelectItem(item)
    → setSelectedItem(item)
    → setShowFlow(true)
    → onItemSelect?.(item)          [your callback]
      → PersonalizationWizard opens

User fills steps 1–5
  → each step calls onUpdate(partialFlowData)
    → wizard merges into flowData state

User clicks "Complete"
  → handleComplete() assembles full BaseFlowData
  → simulates async processing (setTimeout)
  → onComplete(item, completeFlowData)   [your callback]
    → ItemGrid.handleFlowComplete(item, flowData)
      → onFlowComplete?.(item, flowData) [your callback]
      → closes wizard, clears selectedItem
```

---

## Routing Integration

This library has no built-in router. Wire React Router yourself:

```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

<BrowserRouter>
  <ThemeProvider>
    <NavBar />
    <Routes>
      <Route path="/" element={<LandingPage />} />
      <Route path="/gallery" element={<PhotoGrid photos={samplePhotos} />} />
      <Route path="/catalog" element={<ItemGrid items={sampleItems} />} />
      <Route path="/login" element={<LoginForm />} />
    </Routes>
    <Footer />
  </ThemeProvider>
</BrowserRouter>
```

`react-router-dom` is already installed (`^7.1.3`).

---

## State Management

Zustand is installed (`^5.0.6`) but not used in the core components — they rely on local React state. Add a store for cross-component state when needed:

```ts
// src/store/useAppStore.ts
import { create } from 'zustand';

interface AppStore {
  isAuthenticated: boolean;
  user: { name: string; email: string } | null;
  setUser: (user: AppStore['user']) => void;
  logout: () => void;
}

export const useAppStore = create<AppStore>((set) => ({
  isAuthenticated: false,
  user: null,
  setUser: (user) => set({ user, isAuthenticated: !!user }),
  logout: () => set({ user: null, isAuthenticated: false }),
}));
```
