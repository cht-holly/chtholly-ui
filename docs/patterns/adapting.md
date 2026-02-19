# Adapting for a New Industry

> The core pattern: extend the types, replace the data, wire your callbacks.
> Components do not need to be rewritten — they're already parameterized for this.

---

## The Four-Step Playbook

### 1. Define Your Domain Type

Create a new file in `src/types/` that extends `BaseItem`:

```ts
// src/types/ecommerce.ts
import { BaseItem, BaseFlowData } from './base';

export interface Product extends BaseItem {
  category: 'electronics' | 'clothing' | 'books' | 'home';
  price: number;
  currency: string;
  inStock: boolean;
  rating: number;       // 0-5
  reviewCount: number;
  images: string[];
}

export interface CartData extends BaseFlowData {
  shippingAddress: string;
  paymentMethod: 'card' | 'paypal' | 'crypto';
  promoCode?: string;
}
```

### 2. Create Your Sample/Seed Data

```ts
// src/data/products.ts
import { Product } from '@/types/ecommerce';
import { getCategoryInfo } from './sampleItems'; // reuse or override

export const sampleProducts: Product[] = [
  {
    id: 'macbook-pro-16',
    name: 'MacBook Pro 16"',
    category: 'electronics',
    description: 'M3 Max chip, 16" Liquid Retina XDR display.',
    coreThemes: ['performance', 'portability', 'pro workflow'],
    tags: ['apple', 'laptop', 'creative', 'engineering'],
    color: '#1d1d1f',
    isPopular: true,
    isFeatured: true,
    price: 2499,
    currency: 'USD',
    inStock: true,
    rating: 4.8,
    reviewCount: 1204,
    images: ['/products/mbp16-1.jpg'],
  },
  // ...
];
```

### 3. Pass Your Data to Components

```tsx
import { ItemGrid } from '@/components';
import { sampleProducts } from '@/data/products';

<ItemGrid
  items={sampleProducts}          // Product[] satisfies BaseItem[]
  title="Featured Products"
  onItemSelect={(item) => openProductDrawer(item as Product)}
  onFlowComplete={(item, cartData) => addToCart(item as Product, cartData)}
/>
```

### 4. Customize the Wizard Steps (Optional)

Replace or rename the 5 default steps for your flow:

```tsx
// In your adapted wizard or directly in PersonalizationWizard.tsx
const checkoutSteps = [
  { id: 1, title: 'Cart Review',  isRequired: true },
  { id: 2, title: 'Shipping',     isRequired: true },
  { id: 3, title: 'Payment',      isRequired: true },
  { id: 4, title: 'Promo Code',   isRequired: false, isOptional: true },
  { id: 5, title: 'Confirmation', isRequired: true },
];
```

Create new step components following the same `{ item, data, onUpdate }` interface that the default steps use.

---

## Industry Examples

### E-commerce

```
Type:       Product extends BaseItem (+ price, inStock, images)
Data:       src/data/products.ts
Grid:       <ItemGrid items={products} onFlowComplete={addToCart} />
Wizard:     Cart → Shipping → Payment → Promo → Confirm
Auth:       <LoginForm title="Sign in to shop" showSocialLogin={true} />
```

### Healthcare

```
Type:       MedicalService extends BaseItem (+ duration, insuranceAccepted)
Data:       src/data/medicalServices.ts
Grid:       <ItemGrid items={services} onFlowComplete={bookAppointment} />
Wizard:     Service → Provider → Schedule → Insurance → Confirm
Auth:       <LoginForm title="Patient Portal" showSocialLogin={false} />
```

### Education

```
Type:       Course extends BaseItem (+ instructor, level, enrollmentOpen)
Data:       src/data/courses.ts
Grid:       <ItemGrid items={courses} onFlowComplete={enrollInCourse} />
Wizard:     Course → Learning Path → Schedule → Payment → Enroll
Auth:       <LoginForm title="Student Portal" />
```

### Real Estate

```
Type:       Property extends BaseItem (+ price, bedrooms, sqft, address)
Data:       src/data/properties.ts
Grid:       <ItemGrid items={properties} onFlowComplete={scheduleViewing} />
Gallery:    <PhotoGrid photos={propertyPhotos} />  ← great fit for listing photos
Wizard:     Property → Viewing Date → Contact → Qualification → Confirm
```

### Media / Portfolio

```
Type:       Use PhotoItem directly, or extend for video/audio
Data:       src/data/samplePhotos.ts (ready to use)
Hero:       <PhotoHero featuredPhoto={...} />
Gallery:    <PhotoGrid photos={mediaItems} />
Wizard:     Package → Date → Location → Style → Review
```

---

## Category Colors

Update `getCategoryInfo()` in `src/data/sampleItems.ts` to add your categories:

```ts
export const getCategoryInfo = (category: string) => {
  const categories: Record<string, { icon: string; color: string }> = {
    electronics: { icon: '💻', color: 'bg-blue-100 text-blue-800 dark:bg-blue-900/30 dark:text-blue-300' },
    clothing:    { icon: '👕', color: 'bg-purple-100 text-purple-800 dark:bg-purple-900/30 dark:text-purple-300' },
    // ... your categories
  };
  return categories[category] ?? { icon: '📦', color: 'bg-gray-100 text-gray-800' };
};
```

---

## What You Don't Need to Change

- `NavBar`, `Footer`, `ThemeProvider` — already generic
- All UI primitives (`Button`, `Card`, `Badge`, etc.) — already generic
- `LoginForm` — prop-driven, works for any industry
- `ThemeToggle` — universal

> When adapting, read the `AGENT INSTRUCTION` comments at the top of each component file — they list the exact lines to change.
