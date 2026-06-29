[⬅️ Back to Main Guide](../README.md) | [📋 Developer Index](./19_index.md)

# State Management Guide (Frontend)

> **Target Audience**: Frontend Developers  
> **Objective**: Define what goes into global state, what is server-state, and what is local

---

## 1. General Principles

### Simple Rule:
> **"Keep the state at the lowest possible level"**

- If only one component needs it: **Local state** (`useState`)
- If several components on a page need it: **Context or prop drilling**
- If it comes from the server: **Server state** (React Query / TanStack Query)
- If it is needed globally: **Global state** (Zustand)

---

## 2. Tools

| Tool | Usage |
|-------|---------|
| **TanStack Query (React Query)** | All API data fetching (server state) |
| **Zustand** | Global client state (auth, cart, locale, theme) |
| **React Hook Form** | Form state management |
| **URL Search Params** | Filters, sorting, pagination (bookmarkable) |

---

## 3. Server State (TanStack Query)

All data coming from the API must be managed with TanStack Query.

### Query Keys Convention

```typescript
// queryKeys.ts - Centralized query keys
export const queryKeys = {
  // Products
  products: {
    all: ['products'] as const,
    list: (filters: ProductFilters) => ['products', 'list', filters] as const,
    detail: (id: string) => ['products', 'detail', id] as const,
    stock: (variantId: string) => ['products', 'stock', variantId] as const,
  },
  
  // Cart
  cart: {
    current: ['cart'] as const,
  },
  
  // Orders
  orders: {
    all: ['orders'] as const,
    list: (filters: OrderFilters) => ['orders', 'list', filters] as const,
    detail: (id: string) => ['orders', 'detail', id] as const,
  },
  
  // User
  profile: ['profile'] as const,
  wallet: ['wallet'] as const,
  loyalty: ['loyalty'] as const,
  notifications: ['notifications'] as const,
  
  // Admin
  admin: {
    orders: (filters: AdminOrderFilters) => ['admin', 'orders', filters] as const,
    products: (filters: AdminProductFilters) => ['admin', 'products', filters] as const,
    customers: (filters: CustomerFilters) => ['admin', 'customers', filters] as const,
    reports: {
      sales: (period: string) => ['admin', 'reports', 'sales', period] as const,
    },
  },
} as const;
```

### Cache Settings Per Query Type

| Data Type | staleTime | gcTime | refetchOnWindowFocus |
|---------|-----------|--------|---------------------|
| Product detail | 2 minutes | 10 minutes | false |
| Product list | 1 minute | 5 minutes | false |
| Product stock | 30 seconds | 1 minute | true |
| Cart | 0 (always fresh) | 5 minutes | true |
| Orders | 30 seconds | 5 minutes | true |
| Profile | 5 minutes | 30 minutes | false |
| Wallet balance | 0 | 1 minute | true |
| Loyalty | 2 minutes | 10 minutes | false |
| Admin reports | 5 minutes | 30 minutes | false |
| Exchange rates | 30 minutes | 1 hour | false |
| Categories | 10 minutes | 1 hour | false |

### Query Example

```typescript
// hooks/useProduct.ts
export function useProduct(id: string) {
  return useQuery({
    queryKey: queryKeys.products.detail(id),
    queryFn: () => api.products.getById(id),
    staleTime: 2 * 60 * 1000,
    enabled: !!id,
  });
}

// hooks/useCart.ts
export function useCart() {
  return useQuery({
    queryKey: queryKeys.cart.current,
    queryFn: () => api.cart.get(),
    staleTime: 0, // always fresh
    refetchOnWindowFocus: true,
  });
}
```

### Mutation and Cache Invalidation

```typescript
// hooks/useAddToCart.ts
export function useAddToCart() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (item: AddToCartInput) => api.cart.addItem(item),
    onSuccess: () => {
      // Invalidate cart to refetch
      queryClient.invalidateQueries({ queryKey: queryKeys.cart.current });
    },
    onError: (error) => {
      // Show toast with error message
      toast.error(getErrorMessage(error));
    },
  });
}

// hooks/useUpdateProduct.ts (Admin)
export function useUpdateProduct() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: ({ id, data }: { id: string; data: UpdateProductInput }) =>
      api.admin.products.update(id, data),
    
    onSuccess: (updatedProduct) => {
      // Update the detail cache directly (no refetch needed)
      queryClient.setQueryData(
        queryKeys.products.detail(updatedProduct.id),
        updatedProduct
      );
      // Invalidate list caches
      queryClient.invalidateQueries({ queryKey: queryKeys.products.all });
    },
  });
}
```

---

## 4. Global Client State (Zustand)

### Stores

#### Auth Store
```typescript
// stores/auth.ts
interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  permissions: string[];
  
  // Actions
  setUser: (user: User | null) => void;
  login: (user: User) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isAuthenticated: false,
  permissions: [],
  
  setUser: (user) => set({ user, isAuthenticated: !!user }),
  
  login: (user) => set({
    user,
    isAuthenticated: true,
    permissions: user.permissions,
  }),
  
  logout: () => set({
    user: null,
    isAuthenticated: false,
    permissions: [],
  }),
}));
```

#### Locale Store
```typescript
// stores/locale.ts
interface LocaleState {
  locale: string;        // 'fa-IR'
  currency: string;      // 'IRR'
  direction: 'rtl' | 'ltr';
  
  setLocale: (locale: string) => void;
  setCurrency: (currency: string) => void;
}

export const useLocaleStore = create<LocaleState>()(
  persist(
    (set) => ({
      locale: 'fa-IR',
      currency: 'IRR',
      direction: 'rtl',
      
      setLocale: (locale) => set({
        locale,
        direction: ['fa-IR', 'ar-SA'].includes(locale) ? 'rtl' : 'ltr',
      }),
      setCurrency: (currency) => set({ currency }),
    }),
    { name: 'locale-storage' }
  )
);
```

#### UI/Theme Store
```typescript
// stores/ui.ts
interface UIState {
  theme: 'light' | 'dark';
  sidebarOpen: boolean;   // Admin panel only
  cartDrawerOpen: boolean;
  
  toggleTheme: () => void;
  setCartDrawer: (open: boolean) => void;
}
```

#### Cart Store (Guest + Authenticated)
```typescript
// stores/cart.ts
// For guest carts stored in localStorage
interface CartStore {
  guestCartId: string | null;
  itemCount: number;  // For header badge display
  
  setGuestCartId: (id: string) => void;
  setItemCount: (count: number) => void;
}
```

---

## 5. URL State (Search Params)

Filters, sorting, and pagination should be in the URL to be shareable and bookmarkable:

```typescript
// hooks/useProductFilters.ts
import { useSearchParams } from 'next/navigation';

export function useProductFilters() {
  const searchParams = useSearchParams();
  
  return {
    q: searchParams.get('q') ?? '',
    category: searchParams.get('category') ?? '',
    priceMin: Number(searchParams.get('price_min') ?? 0),
    priceMax: Number(searchParams.get('price_max') ?? 0),
    sort: searchParams.get('sort') ?? 'created_at',
    order: (searchParams.get('order') ?? 'desc') as 'asc' | 'desc',
    page: Number(searchParams.get('page') ?? 1),
  };
}
```

---

## 6. Form State (React Hook Form)

```typescript
// In all complex forms
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const addressSchema = z.object({
  recipient_name: z.string().min(2).max(200),
  recipient_phone: z.string().regex(/^09[0-9]{9}$/),
  postal_code: z.string().regex(/^[0-9]{10}$/),
  // ...
});

export function AddressForm() {
  const form = useForm({
    resolver: zodResolver(addressSchema),
    defaultValues: { /* ... */ },
  });
  
  const mutation = useAddAddress();
  
  return (
    <form onSubmit={form.handleSubmit((data) => mutation.mutate(data))}>
      {/* ... */}
    </form>
  );
}
```

---

## 7. Real-time State (WebSocket)

```typescript
// hooks/useRealtime.ts
export function useOrderUpdates(orderId: string) {
  const queryClient = useQueryClient();
  
  useEffect(() => {
    const ws = new WebSocket(`wss://api.store.com/ws?token=${getToken()}`);
    
    ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      
      if (message.event === 'order.status_changed' && 
          message.payload.order_id === orderId) {
        // Update React Query cache directly
        queryClient.setQueryData(
          queryKeys.orders.detail(orderId),
          (old: Order) => ({ ...old, status: message.payload.new_status })
        );
      }
    };
    
    return () => ws.close();
  }, [orderId]);
}
```

---

## 8. Error Handling

```typescript
// utils/api-error.ts
export function getErrorMessage(error: unknown): string {
  if (error instanceof ApiError) {
    return ERROR_MESSAGES[error.code] ?? error.message;
  }
  return 'An error occurred. Please try again.';
}

// ERROR_MESSAGES map (English)
const ERROR_MESSAGES: Record<string, string> = {
  AUTH_INVALID_CREDENTIALS: 'Incorrect email or password.',
  CART_INSUFFICIENT_STOCK: 'Insufficient stock.',
  WALLET_INSUFFICIENT_BALANCE: 'Insufficient wallet balance.',
  // ... (from error_codes.md)
};
```

---

## 9. Suggested Directory Structure (Frontend)

```
app/
├── (storefront)/
│   ├── page.tsx              ← Home
│   ├── products/
│   ├── cart/
│   ├── checkout/
│   └── orders/
├── (auth)/
│   └── auth/
├── (customer)/
│   ├── profile/
│   ├── wallet/
│   └── loyalty/
├── (b2b)/
│   └── b2b/
├── (vendor)/
│   └── vendor/
└── (admin)/
    └── admin/

components/
├── ui/                       ← Generic: Button, Input, Modal
├── layout/                   ← Header, Footer, Sidebar
├── product/                  ← ProductCard, ProductGallery
├── cart/                     ← CartDrawer, CartItem
├── checkout/                 ← CheckoutSteps, PaymentMethod
├── order/                    ← OrderStatus, OrderItem
└── admin/                    ← AdminTable, AdminFilters

hooks/
├── useProduct.ts
├── useCart.ts
├── useOrders.ts
├── useAuth.ts
└── useLocale.ts

stores/
├── auth.ts
├── locale.ts
├── ui.ts
└── cart.ts                   ← Guest cart only

utils/
├── api.ts                    ← Axios/Fetch client
├── api-error.ts
├── date.ts                   ← Conversion utilities
├── number.ts                 ← Price formatting
└── validation.ts             ← Validators
```
