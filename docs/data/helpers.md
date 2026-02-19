# Sample Data & Helper Functions

> Source: `src/data/`
> Sample data is for development and demonstration. Replace it with real data from your backend.

---

## sampleItems (`src/data/sampleItems.ts`)

9 `BaseItem` objects across 5 categories. Used as default data for `ItemGrid` demos.

| ID | Name | Category | Popular | Featured |
|----|------|----------|---------|----------|
| `focus-flow` | Focus Flow | productivity | Yes | Yes |
| `creative-catalyst` | Creative Catalyst | creativity | No | Yes |
| `mindful-balance` | Mindful Balance | wellness | Yes | No |
| `adventure-seeker` | Adventure Seeker | lifestyle | No | No |
| `strategic-leader` | Strategic Leader | business | Yes | Yes |
| `connection-builder` | Connection Builder | business | No | No |
| `energy-optimizer` | Energy Optimizer | health | Yes | No |
| `recovery-master` | Recovery Master | health | No | No |
| `skill-accelerator` | Skill Accelerator | learning | Yes | Yes |

**Category metadata** (icons + colors) is defined in `getCategoryInfo()`. Update this function when you add custom categories.

---

## Helper Functions (`src/data/sampleItems.ts`)

All functions operate on the `sampleItems` array. Import and replace with API calls for production.

```ts
import {
  sampleItems,
  getCategoryInfo,
  getPopularItems,
  getFeaturedItems,
  getItemsByCategory,
  getAllCategories,
  searchItems,
} from '@/data/sampleItems';
```

### `getCategoryInfo(category: string)`

Returns display metadata for a category string.

```ts
const info = getCategoryInfo('productivity');
// { icon: '⚡', color: 'bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200' }
```

Used by `ItemGrid` to color-code category badges. Define entries for your categories here.

---

### `getPopularItems()`

```ts
const popular = getPopularItems();
// Returns BaseItem[] where isPopular === true
```

---

### `getFeaturedItems()`

```ts
const featured = getFeaturedItems();
// Returns BaseItem[] where isFeatured === true
```

---

### `getItemsByCategory(category: string)`

```ts
const wellness = getItemsByCategory('wellness');
// Returns BaseItem[] matching the given category
```

---

### `getAllCategories()`

```ts
const categories = getAllCategories();
// Returns string[] of unique category values from sampleItems
```

Use to populate filter dropdowns.

---

### `searchItems(query: string)`

```ts
const results = searchItems('focus');
// Full-text search across: name, description, tags, coreThemes
// Case-insensitive. Returns BaseItem[].
```

---

## samplePhotos (`src/data/samplePhotos.ts`)

20+ `PhotoItem` objects with realistic photography metadata. Covers wedding, portrait, and landscape categories with images sourced from Unsplash.

```ts
import { samplePhotos } from '@/data/samplePhotos';

// Find featured photos
const hero = samplePhotos.find(p => p.isPortfolioFeatured);

// Filter by category
const weddings = samplePhotos.filter(p => p.category === 'wedding');

// Filter by camera brand
const canonShots = samplePhotos.filter(p => p.camera.brand === 'Canon');
```

Each `PhotoItem` includes:
- `imageUrl` + `thumbnailUrl` (Unsplash URLs, replace with your CDN)
- `aspectRatio` (float, used by masonry layout)
- Full `camera` info (brand, model, lens, aperture, shutter, ISO, focal length)
- `location` (city, country, venue)
- `shootDetails` (date, time of day, lighting, client type)
- `caption` and `story` text

---

## Replacing Sample Data

When you're ready to connect real data:

1. Define your domain type extending `BaseItem` (see `docs/data/types.md`)
2. Fetch from your API in a React Query query or `useEffect`
3. Pass the result directly to `ItemGrid`, `PhotoGrid`, etc. — the components accept `BaseItem[]` or `PhotoItem[]`

```ts
// Example with TanStack Query (already installed)
import { useQuery } from '@tanstack/react-query';

const { data: items = [] } = useQuery({
  queryKey: ['items'],
  queryFn: () => fetch('/api/items').then(r => r.json()),
});

<ItemGrid items={items} title="Live Data" />
```
