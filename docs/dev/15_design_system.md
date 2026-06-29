[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# Design System Specification

> **Target Audience**: Frontend Developers and UI/UX Designers  
> **Objective**: Define a unified design system for all applications

---

## 1. Typography

### Fonts

```css
/* Persian Font - Primary */
@import url('https://cdn.fontcdn.ir/Font/Persian/Vazirmatn/Vazirmatn.css');

/* English Font */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

:root {
  --font-persian: 'Vazirmatn', sans-serif;
  --font-latin: 'Inter', sans-serif;
}

/* Apply font based on locale */
[lang="fa"], [lang="fa-IR"] {
  font-family: var(--font-persian);
}

[lang="en"], [lang="en-US"] {
  font-family: var(--font-latin);
}
```

### Typography Scale

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|---------|
| `text-xs` | 12px | 1.5 | 400 | Badge, small label |
| `text-sm` | 14px | 1.5 | 400 | Helper text, metadata |
| `text-base` | 16px | 1.6 | 400 | Body text |
| `text-lg` | 18px | 1.5 | 500 | Highlighted text |
| `text-xl` | 20px | 1.4 | 600 | Small heading (H4) |
| `text-2xl` | 24px | 1.3 | 600 | Heading (H3) |
| `text-3xl` | 30px | 1.2 | 700 | Large heading (H2) |
| `text-4xl` | 36px | 1.1 | 700 | Hero heading (H1) |
| `text-5xl` | 48px | 1.0 | 700 | Landing heading |

---

## 2. Color System

### Main Palette (HSL-based)

```css
:root {
  /* Primary - Blue (Brand) */
  --primary-50:  hsl(214, 100%, 97%);
  --primary-100: hsl(214, 95%, 93%);
  --primary-200: hsl(213, 97%, 87%);
  --primary-300: hsl(212, 96%, 78%);
  --primary-400: hsl(213, 94%, 68%);
  --primary-500: hsl(217, 91%, 60%);  /* Main */
  --primary-600: hsl(221, 83%, 53%);
  --primary-700: hsl(224, 76%, 48%);
  --primary-800: hsl(226, 71%, 40%);
  --primary-900: hsl(224, 64%, 33%);

  /* Success - Green */
  --success-50:  hsl(138, 76%, 97%);
  --success-500: hsl(142, 71%, 45%);
  --success-700: hsl(142, 73%, 35%);

  /* Warning - Yellow */
  --warning-50:  hsl(48, 100%, 96%);
  --warning-500: hsl(38, 92%, 50%);
  --warning-700: hsl(32, 95%, 44%);

  /* Error - Red */
  --error-50:  hsl(0, 86%, 97%);
  --error-500: hsl(0, 72%, 51%);
  --error-700: hsl(0, 74%, 42%);

  /* Neutral - Gray */
  --gray-50:  hsl(210, 40%, 98%);
  --gray-100: hsl(210, 40%, 96%);
  --gray-200: hsl(214, 32%, 91%);
  --gray-300: hsl(213, 27%, 84%);
  --gray-400: hsl(215, 20%, 65%);
  --gray-500: hsl(215, 16%, 47%);
  --gray-600: hsl(215, 19%, 35%);
  --gray-700: hsl(215, 25%, 27%);
  --gray-800: hsl(217, 33%, 17%);
  --gray-900: hsl(222, 47%, 11%);
}
```

### Light Mode Semantic Tokens

```css
:root {
  --color-bg-primary:    var(--gray-50);
  --color-bg-secondary:  #ffffff;
  --color-bg-tertiary:   var(--gray-100);
  
  --color-text-primary:   var(--gray-900);
  --color-text-secondary: var(--gray-600);
  --color-text-disabled:  var(--gray-400);
  --color-text-inverse:   #ffffff;
  
  --color-border-default: var(--gray-200);
  --color-border-strong:  var(--gray-300);
  
  --color-action-primary:       var(--primary-600);
  --color-action-primary-hover: var(--primary-700);
  --color-action-primary-text:  #ffffff;
}
```

### Dark Mode Semantic Tokens

```css
[data-theme="dark"] {
  --color-bg-primary:    var(--gray-900);
  --color-bg-secondary:  var(--gray-800);
  --color-bg-tertiary:   var(--gray-700);
  
  --color-text-primary:   var(--gray-50);
  --color-text-secondary: var(--gray-400);
  --color-text-disabled:  var(--gray-600);
  
  --color-border-default: var(--gray-700);
  --color-border-strong:  var(--gray-600);
  
  --color-action-primary:       var(--primary-500);
  --color-action-primary-hover: var(--primary-400);
}
```

---

## 3. Spacing Scale

```css
:root {
  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-5:  20px;
  --space-6:  24px;
  --space-8:  32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;
}
```

---

## 4. Border Radius

```css
:root {
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-full: 9999px;
}
```

---

## 5. Shadow

```css
:root {
  --shadow-sm:  0 1px 2px rgba(0,0,0,0.05);
  --shadow-md:  0 4px 6px -1px rgba(0,0,0,0.07), 0 2px 4px -1px rgba(0,0,0,0.06);
  --shadow-lg:  0 10px 15px -3px rgba(0,0,0,0.08), 0 4px 6px -2px rgba(0,0,0,0.05);
  --shadow-xl:  0 20px 25px -5px rgba(0,0,0,0.1), 0 10px 10px -5px rgba(0,0,0,0.04);
  --shadow-2xl: 0 25px 50px -12px rgba(0,0,0,0.25);
}
```

---

## 6. Base Components

### Button Variants

```
Primary    → solid, color=primary
Secondary  → outlined, color=primary
Tertiary   → ghost, color=primary
Danger     → solid, color=error
Success    → solid, color=success
```

### Sizes

```
sm: h-8,  px-3, text-sm
md: h-10, px-4, text-base  (default)
lg: h-12, px-6, text-lg
xl: h-14, px-8, text-xl
```

### States

- Default
- Hover: brightness 5% darker
- Active: scale(0.98) + brightness 10% darker
- Disabled: opacity-50, cursor-not-allowed
- Loading: inner spinner, disabled

---

## 7. Custom Store Components

### ProductCard
```
┌────────────────────┐
│   [Image 4:3]      │  ← Badge (Discount/New/Limited)
│                    │
├────────────────────┤
│ Product Name       │  ← max 2 lines
│ Brand              │
│                    │
│ ~~~~~ 1,500,000   │  ← Old Price
│ 1,250,000 Toman   │  ← New Price (bold, primary)
│                    │
│ ★★★★☆ (4.2) 128   │  ← Rating
│                    │
│ [Add to Cart]     │  ← CTA
└────────────────────┘
```

### Price Display
```typescript
// utils/number.ts
export function formatPrice(
  amount: string | number,
  currency: string = 'IRR',
  locale: string = 'fa-IR'
): string {
  const num = typeof amount === 'string' ? parseFloat(amount) : amount;
  
  if (currency === 'IRR' && locale === 'fa-IR') {
    // Convert to Toman
    const toman = num / 10;
    return new Intl.NumberFormat('fa-IR').format(toman) + ' Toman';
  }
  
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
  }).format(num);
}
```

### Order Status Badge Colors

| Status | Color | Background |
|--------|-------|---------|
| `pending_payment` | warning | Yellow |
| `confirmed` | primary | Blue |
| `processing` | primary | Blue |
| `shipped` | info | Purple |
| `delivered` | success | Green |
| `cancelled` | error | Red |
| `refunded` | gray | Gray |

### Stock Indicator

```
● In Stock (Green)          → available_quantity > threshold
● Low Stock (Yellow)        → 0 < available_quantity <= threshold  
● Out of Stock (Red/Gray)   → available_quantity = 0
```

---

## 8. Responsive Breakpoints

```css
/* Mobile First */
:root {
  --breakpoint-sm:  640px;   /* Small phone landscape */
  --breakpoint-md:  768px;   /* Tablet portrait */
  --breakpoint-lg:  1024px;  /* Tablet landscape / Small laptop */
  --breakpoint-xl:  1280px;  /* Desktop */
  --breakpoint-2xl: 1536px;  /* Large desktop */
}
```

### Grid System

```
Mobile:  1 column
sm:      2 columns (product grid)
md:      2-3 columns
lg:      3-4 columns
xl:      4-5 columns (product grid)
```

---

## 9. Motion & Animation

```css
:root {
  /* Duration */
  --duration-fast:   100ms;
  --duration-normal: 200ms;
  --duration-slow:   300ms;
  --duration-slower: 500ms;
  
  /* Easing */
  --ease-in:       cubic-bezier(0.4, 0, 1, 1);
  --ease-out:      cubic-bezier(0, 0, 0.2, 1);
  --ease-in-out:   cubic-bezier(0.4, 0, 0.2, 1);
  --ease-spring:   cubic-bezier(0.34, 1.56, 0.64, 1);
}

/* Reduce motion for accessibility */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Animation Standards

| Interaction | Duration | Easing |
|-------|----------|--------|
| Button hover | 100ms | ease-out |
| Modal open | 300ms | ease-out |
| Drawer slide | 300ms | ease-in-out |
| Page transition | 200ms | ease-in-out |
| Toast appear | 200ms | ease-spring |
| Loading skeleton | 1500ms | ease-in-out (loop) |
| Dropdown | 150ms | ease-out |

---

## 10. RTL Support

```css
/* Use logical properties instead of physical */

/* ✅ Correct */
padding-inline-start: 16px;
margin-inline-end: 8px;
border-inline-start: 1px solid;

/* ❌ Incorrect */
padding-left: 16px;
margin-right: 8px;
border-left: 1px solid;
```

### Navigation Menu (RTL)
- In `fa-IR`: Menu from the right, icons on the right
- In `en-US`: Menu from the left, icons on the left

### Numbers
- `fa-IR`: `1,234,567` (Eastern Arabic numerals example removed)
- `en-US`: `1,234,567`
