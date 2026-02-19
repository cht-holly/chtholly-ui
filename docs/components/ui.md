# UI Primitives

> Source: `src/components/ui/`
> Thin wrappers over [shadcn/ui](https://ui.shadcn.com) components built on Radix UI. All are accessible out of the box. Pass `className` to override styles with Tailwind.

---

## Button

**Source:** `src/components/ui/button.tsx`

```tsx
import { Button } from '@/components';

<Button>Default</Button>
<Button variant="outline">Outline</Button>
<Button variant="ghost">Ghost</Button>
<Button variant="destructive">Delete</Button>
<Button size="sm">Small</Button>
<Button size="lg">Large</Button>
<Button disabled>Disabled</Button>
<Button className="bg-gradient-to-r from-blue-600 to-purple-600">Gradient</Button>
```

**Variants:** `default` | `outline` | `ghost` | `destructive` | `secondary` | `link`
**Sizes:** `default` | `sm` | `lg` | `icon`

---

## Card

**Source:** `src/components/ui/card.tsx`

```tsx
import { Card, CardHeader, CardTitle, CardDescription, CardContent } from '@/components';

<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Subtitle or description text</CardDescription>
  </CardHeader>
  <CardContent>
    Main content area
  </CardContent>
</Card>
```

---

## Badge

**Source:** `src/components/ui/badge.tsx`

```tsx
import { Badge } from '@/components';

<Badge>Default</Badge>
<Badge variant="secondary">Secondary</Badge>
<Badge variant="outline">Outline</Badge>
<Badge variant="destructive">Error</Badge>
```

---

## Input

**Source:** `src/components/ui/input.tsx`

```tsx
import { Input, Label } from '@/components';

<div className="grid gap-2">
  <Label htmlFor="email">Email</Label>
  <Input id="email" type="email" placeholder="you@example.com" />
</div>
```

---

## Textarea

**Source:** `src/components/ui/textarea.tsx`

```tsx
import { Textarea } from '@/components';

<Textarea placeholder="Describe your goal..." rows={4} />
```

---

## Avatar

**Source:** `src/components/ui/avatar.tsx`

```tsx
import { Avatar, AvatarImage, AvatarFallback } from '@/components';

<Avatar>
  <AvatarImage src="/photo.jpg" alt="Jane Doe" />
  <AvatarFallback>JD</AvatarFallback>  {/* shown if image fails */}
</Avatar>
```

---

## Progress

**Source:** `src/components/ui/progress.tsx`

Used in `PersonalizationWizard` header to show step completion. `value` is 0–100.

```tsx
import { Progress } from '@/components';

<Progress value={60} />  {/* 60% filled */}
```

---

## Tabs

**Source:** `src/components/ui/tabs.tsx`

```tsx
import { Tabs, TabsList, TabsTrigger, TabsContent } from '@/components';

<Tabs defaultValue="overview">
  <TabsList>
    <TabsTrigger value="overview">Overview</TabsTrigger>
    <TabsTrigger value="details">Details</TabsTrigger>
  </TabsList>
  <TabsContent value="overview">Overview content</TabsContent>
  <TabsContent value="details">Details content</TabsContent>
</Tabs>
```

---

## NavigationMenu

**Source:** `src/components/ui/navigation-menu.tsx`
Used by `NavMenu`. Radix `NavigationMenu` with keyboard navigation, hover delays, and ARIA roles.

```tsx
import {
  NavigationMenu, NavigationMenuList, NavigationMenuItem,
  NavigationMenuTrigger, NavigationMenuContent, NavigationMenuLink
} from '@/components';

<NavigationMenu>
  <NavigationMenuList>
    <NavigationMenuItem>
      <NavigationMenuTrigger>Products</NavigationMenuTrigger>
      <NavigationMenuContent>
        <NavigationMenuLink href="/products">All Products</NavigationMenuLink>
      </NavigationMenuContent>
    </NavigationMenuItem>
  </NavigationMenuList>
</NavigationMenu>
```

> Read the source or the [Radix docs](https://www.radix-ui.com/primitives/docs/components/navigation-menu) for animation and viewport configuration details.

---

## DropdownMenu

**Source:** `src/components/ui/dropdown-menu.tsx`
Used by `UserNav`. Radix `DropdownMenu` with keyboard navigation and focus management.

```tsx
import {
  DropdownMenu, DropdownMenuTrigger,
  DropdownMenuContent, DropdownMenuItem
} from '@/components';

<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <Button variant="ghost">Options</Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end">
    <DropdownMenuItem onClick={handleEdit}>Edit</DropdownMenuItem>
    <DropdownMenuItem onClick={handleDelete} className="text-destructive">
      Delete
    </DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

---

## Utility: cn()

**Source:** `src/lib/utils.ts`

Merges Tailwind class names, handling conflicts correctly. Use this whenever you conditionally apply classes.

```tsx
import { cn } from '@/lib/utils';

<div className={cn(
  "base-class another-class",
  isActive && "active-class",
  variant === 'large' && "text-lg px-6"
)} />
```

Backed by `clsx` + `tailwind-merge`. Always prefer `cn()` over string concatenation for Tailwind classes.
