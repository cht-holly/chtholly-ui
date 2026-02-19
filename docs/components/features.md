# Feature Components

> Source: `src/components/features/`
> The two core interactive building blocks of the library.

---

## ItemGrid

**Source:** `src/components/features/ItemGrid.tsx`

Responsive grid of cards. Each card represents a `BaseItem`. Clicking a card opens `PersonalizationWizard` as a modal. The grid is self-contained — it manages selected item state internally.

**Layout:** 1 column (mobile) → 2 columns (`sm:`) → 3 columns (`lg:`)

```tsx
import { ItemGrid } from '@/components';
import { sampleItems } from '@/data/sampleItems';

// Basic
<ItemGrid items={sampleItems} title="Featured Items" />

// With callbacks
<ItemGrid
  items={filteredItems}
  title="Results"
  onItemSelect={(item) => console.log('card clicked', item.id)}
  onFlowComplete={(item, flowData) => saveToBackend(item, flowData)}
/>

// Empty state (shown automatically when items=[])
<ItemGrid items={[]} showEmpty={true} />
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `items` | `BaseItem[]` | required | Items to display in the grid |
| `title` | `string` | — | Optional heading above the grid |
| `showEmpty` | `boolean` | `true` | Show empty-state message when `items` is empty |
| `onItemSelect` | `(item: BaseItem) => void` | — | Called when a card is clicked (before wizard opens) |
| `onFlowComplete` | `(item: BaseItem, flowData: BaseFlowData) => void` | — | Called when wizard completes |

**Adapting:** Replace `BaseItem` with your domain type. The card renders `name`, `category`, `description`, `coreThemes`, `isPopular`, and `isFeatured` — all from `BaseItem`. Category colors/icons come from `getCategoryInfo()` in `src/data/sampleItems.ts`; update that function for your categories.

---

## PersonalizationWizard

**Source:** `src/components/features/wizard/PersonalizationWizard.tsx`

5-step modal wizard with animated step transitions (Framer Motion). Manages its own step state and `BaseFlowData` accumulation. Renders as a fixed overlay (`z-50`).

```tsx
import { PersonalizationWizard } from '@/components';

<PersonalizationWizard
  item={selectedItem}
  onComplete={(item, flowData) => {
    // flowData contains: goal, currentSituation, challenges,
    // desiredOutcomes, customizations, preferences
    handleCompletion(item, flowData);
  }}
  onClose={() => setShowWizard(false)}
/>
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| `item` | `BaseItem` | The item being personalized |
| `onComplete` | `(item: BaseItem, flowData: BaseFlowData) => void` | Called when user clicks "Complete" on step 5 |
| `onClose` | `() => void` | Called when user clicks X or dismisses the modal |

**Steps:**

| # | Title | Component | Required | Collects |
|---|-------|-----------|----------|---------|
| 1 | Set Your Goal | `GoalStep` | Yes | `flowData.goal` |
| 2 | Add Context | `ContextStep` | No | `currentSituation`, `challenges`, `desiredOutcomes` |
| 3 | Customize | `CustomizationStep` | Yes | `customizations.style/approach/timeframe/intensity` |
| 4 | Preferences | `PreferencesStep` | No | `preferences` (free-form) |
| 5 | Review & Generate | `ReviewStep` | Yes | Confirmation + submit |

Optional steps (2 and 4) show a **Skip** button. Skipping auto-fills sensible defaults so `onComplete` always receives a complete `BaseFlowData`.

**Navigation rules:**
- "Next" disabled until current required step has data (`canProceed()`)
- Completed steps are clickable for back-navigation
- Step 5 shows a spinner during the async completion (`isProcessing`)

**Adapting steps:** Each step component receives `{ item, data, onUpdate }`. Replace step components in the `switch` in `renderStepContent()` with your own. See `src/components/features/wizard/steps/` for the interface each step must implement.

---

## Wizard Step Interface

All step components share this interface:

```tsx
interface StepProps {
  item: BaseItem;
  data: Partial<BaseFlowData>;
  onUpdate: (updates: Partial<BaseFlowData>) => void;
  isProcessing?: boolean; // ReviewStep only
}
```

> Read each step's source file for exact form fields and validation logic — they're the best reference for building custom steps.
