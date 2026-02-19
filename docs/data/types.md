# Data Types

> Source: `src/types/`
> The type system is the backbone of adaptation. Read `base.ts` before building anything new.

---

## Core Types (`src/types/base.ts`)

### BaseItem

The universal entity. Every domain object in this library extends this interface.

```ts
interface BaseItem {
  id: string;
  name: string;              // Human-readable label
  category: string;          // Define as a union type for your domain
  description: string;
  coreThemes: string[];      // Key attributes/features (shown as badges in ItemGrid)
  tags: string[];            // Flexible taxonomy for filtering
  iconUrl?: string;
  color: string;             // Hex or Tailwind color token for card theming
  isPopular?: boolean;       // Shown as "Popular" badge in ItemGrid
  isFeatured?: boolean;      // Shown as "Featured" badge in ItemGrid
  metadata?: Record<string, any>; // Escape hatch for domain-specific fields
}
```

**Extend it for your domain:**

```ts
// E-commerce
interface Product extends BaseItem {
  category: 'electronics' | 'clothing' | 'books' | 'home';
  price: number;
  currency: string;
  inStock: boolean;
  images: string[];
}

// Healthcare
interface MedicalService extends BaseItem {
  category: 'therapy' | 'diagnostics' | 'surgery' | 'wellness';
  duration: number;         // minutes
  insuranceAccepted: string[];
  providerTypes: string[];
}

// Education
interface Course extends BaseItem {
  category: 'engineering' | 'design' | 'business' | 'science';
  instructor: string;
  durationHours: number;
  level: 'beginner' | 'intermediate' | 'advanced';
  enrollmentOpen: boolean;
}
```

---

### BaseFlowData

Wizard form state. Accumulated across all 5 steps of `PersonalizationWizard`.

```ts
interface BaseFlowData {
  goal: string;                    // Step 1: primary objective
  currentSituation: string;        // Step 2: context (optional)
  challenges: string[];            // Step 2: obstacles (optional)
  desiredOutcomes: string[];       // Step 2: success criteria (optional)
  customizations: {
    style: string;                 // Step 3: tone/style choice
    approach: string;              // Step 3: method choice
    timeframe: string;             // Step 3: when/duration
    intensity: 1 | 2 | 3 | 4 | 5; // Step 3: effort level
  };
  preferences?: Record<string, any>; // Step 4: free-form (optional)
}
```

**Extend for your wizard:**

```ts
// Photography booking wizard
interface PhotoBookingData extends BaseFlowData {
  eventType: PhotoCategory;
  eventDate: Date;
  hours: number;
  budget: { min: number; max: number; currency: string };
  contactInfo: { name: string; email: string; phone: string };
}
```

---

### GeneratedResult

The output of a completed wizard flow. Store or display this after `onFlowComplete` fires.

```ts
interface GeneratedResult {
  id: string;
  itemId: string;            // References the BaseItem
  title: string;
  content: any[];            // Flexible — could be text, photos, products
  output?: Blob | string;    // Generated file or URL
  outputUrl?: string;
  metadata?: Record<string, any>;
  createdAt: Date;
}
```

---

### FlowStep

Configuration object for wizard step metadata. Used to define the step list inside `PersonalizationWizard`.

```ts
interface FlowStep {
  id: number;
  title: string;
  description: string;
  isRequired: boolean;
  component?: string;        // React component name for this step
}
```

---

### UserPreferences

Tracks what a user has selected and completed. Persist this to your backend or `localStorage`.

```ts
interface UserPreferences {
  selectedItems: string[];    // IDs of BaseItems the user has interacted with
  completedFlows: string[];   // IDs of completed wizard flows
  customSettings: Record<string, any>;
  lastActivity: Date;
}
```

---

## Photography Types (`src/types/photography.ts`)

Demonstrates the full extension pattern for a specific industry.

### PhotoItem

```ts
interface PhotoItem extends BaseItem {
  imageUrl: string;
  thumbnailUrl: string;
  aspectRatio: number;           // width/height — used for masonry layout

  camera: CameraInfo;
  location: LocationInfo;
  shootDetails: ShootDetails;

  category: PhotoCategory;       // 'wedding' | 'portrait' | 'landscape' | 'commercial' | 'street'
  tags: PhotoTag[];              // 30+ style/technical/subject tags

  isPortfolioFeatured: boolean;
  isClientWork: boolean;
  isBestWork: boolean;

  caption?: string;
  story?: string;
  series?: string;
}
```

### Supporting Interfaces

```ts
interface CameraInfo {
  brand: CameraBrand;            // 'Canon' | 'Nikon' | 'Sony' | 'Fujifilm' | ...
  model: string;
  lens: string;
  settings: {
    aperture: string;            // "f/2.8"
    shutter: string;             // "1/250s"
    iso: number;
    focalLength: string;         // "85mm"
  };
}

interface LocationInfo {
  city: string;
  country: string;
  venue?: string;
  region?: string;
  coordinates?: { lat: number; lng: number };
}

interface ShootDetails {
  date: Date;
  timeOfDay: 'morning' | 'afternoon' | 'evening' | 'night';
  lighting: 'natural' | 'studio' | 'mixed' | 'available';
  clientType: 'wedding' | 'portrait' | 'commercial' | 'personal' | 'event';
  duration?: number;             // hours
}
```

### PhotoFilters

Used internally by `PhotoGrid` for the filter bar state.

```ts
interface PhotoFilters {
  categories: PhotoCategory[];
  tags: PhotoTag[];
  locations: string[];
  cameraBrands: CameraBrand[];
  dateRange?: { start: Date; end: Date };
  clientTypes: string[];
  featured?: boolean;
  search?: string;
}
```

---

## Type Pattern Summary

```
BaseItem           ← extend for your domain entity
  └── PhotoItem    ← photography example
  └── Product      ← e-commerce (your implementation)
  └── Course       ← education (your implementation)

BaseFlowData       ← extend for your wizard's form data
  └── PhotoBookingData

GeneratedResult    ← output of any completed flow
FlowStep           ← step config metadata
UserPreferences    ← user state tracking
```

> The source files have inline adaptation examples in comments. Read them.
