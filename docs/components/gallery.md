# Gallery Components

> Source: `src/components/features/gallery/`
> Photography-specific module. Swap `PhotoItem` for any media type.

---

## PhotoGrid

**Source:** `src/components/features/gallery/PhotoGrid.tsx`

Masonry grid for displaying `PhotoItem` collections. Includes a filter bar (category, location, camera brand) and progressive image loading. Works with the sample data in `src/data/samplePhotos.ts` out of the box.

```tsx
import { PhotoGrid } from '@/components';
import { samplePhotos } from '@/data/samplePhotos';

<PhotoGrid photos={samplePhotos} />
```

**What it renders:**
- Filter bar with `PhotoCategory`, location, and `CameraBrand` filters
- Masonry layout where card height adapts to `photo.aspectRatio`
- On hover: overlay with photo name, location, camera settings
- Empty state when filters produce no results

**Adapting:** `PhotoItem` extends `BaseItem` — to use this for a different media type (video reels, product images, artwork), extend `BaseItem` with your media-specific fields and update the card's hover overlay to show relevant metadata. See `src/types/photography.ts` for the extension pattern.

**Filter types used:**

```ts
// From src/types/photography.ts
type PhotoCategory = 'wedding' | 'portrait' | 'landscape' | 'commercial' | 'street';
type CameraBrand = 'Canon' | 'Nikon' | 'Sony' | 'Fujifilm' | 'Leica' | 'Olympus' | 'Panasonic' | 'Other';

interface PhotoFilters {
  categories: PhotoCategory[];
  tags: PhotoTag[];
  locations: string[];
  cameraBrands: CameraBrand[];
  dateRange?: { start: Date; end: Date };
  featured?: boolean;
  search?: string;
}
```

> Read `PhotoGrid.tsx` to see exactly how filters are applied and how the masonry column calculation works — the layout logic is non-trivial.

---

## PhotoHero

**Source:** `src/components/features/gallery/PhotoHero.tsx`

Full-width hero section for a photography portfolio or any visual-first landing experience. Features parallax scroll effect, animated entrance text, and a featured photo background.

```tsx
import { PhotoHero } from '@/components';
import { samplePhotos } from '@/data/samplePhotos';

const featuredPhoto = samplePhotos.find(p => p.isPortfolioFeatured);

<PhotoHero
  featuredPhoto={featuredPhoto}
  photographerName="Jane Doe"
  tagline="Capturing moments that matter"
  onBookSession={() => router.push('/book')}
  onViewPortfolio={() => scrollToGallery()}
/>
```

**Visual features:**
- Background image from `featuredPhoto.imageUrl` with dark overlay
- Parallax scroll using `framer-motion` `useScroll` + `useTransform`
- Animated text entrance (`opacity` + `y` spring)
- Two CTA buttons (primary + secondary)

**Adapting:** Replace `featuredPhoto` with any object that has an `imageUrl`. The parallax and animation logic is self-contained — you only need to provide the background image URL and copy text.

> Read the source for the `useScroll`/`useTransform` implementation if you want to tune the parallax depth or spring config.
