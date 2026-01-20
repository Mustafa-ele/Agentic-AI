# Frontend Track Learning Path

> **For**: Learners primarily working on the Frontend service (Next.js, React, TypeScript)

---

## Track Overview

| Attribute | Value |
|-----------|-------|
| **Primary Language** | TypeScript |
| **Framework** | Next.js 15, React 19 |
| **State Management** | Zustand, SWR |
| **Styling** | TailwindCSS, shadcn/ui |
| **Total Time** | ~12-15 hours |

---

## Learning Order

### Step 1: Common Concepts (Required - ~6 hours)

Complete these from the main LEARNING_PATHWAY before starting frontend-specific concepts:

| # | Concept | Time | Priority |
|---|---------|------|----------|
| 1 | Microservices Architecture | 45 min | Must |
| 2 | Multi-Tenancy | 45 min | Must |
| 4 | API Design (RESTful) | 30 min | Must |
| 5 | Authentication & RBAC | 45 min | Must |
| 7 | Async Programming | 45 min | Must |
| 8 | Streaming (SSE) | 30 min | Must |

### Step 2: Frontend Phase 1 (Core - ~6 hours)

| # | Concept | Time | File Reference |
|---|---------|------|----------------|
| 16 | TypeScript Type System | 45 min | All .tsx files |
| 25 | React Fundamentals | 60 min | components/*.tsx |
| 26 | Next.js App Router | 45 min | app/ directory |
| 27 | State Management (Zustand) | 30 min | store/*.ts |
| 30 | Custom Hooks | 45 min | hooks/*.ts |
| 19 | Zod Validation | 30 min | Form validation |

### Step 3: Frontend Phase 2 (Deeper - ~3 hours)

| # | Concept | Time | When to Learn |
|---|---------|------|---------------|
| 28 | TailwindCSS | 45 min | Before styling work |
| 29 | shadcn/ui Components | 30 min | Before UI work |
| 10 | Error Handling & Logging | 30 min | Before error states |
| 11 | Testing Strategies | 60 min | Before writing tests |

---

## Key Files to Study

```
frontend/
├── app/                    # Next.js App Router pages
│   ├── (main)/            # Main authenticated routes
│   │   ├── chat/          # Chat interface
│   │   └── document-library/
│   └── layout.tsx         # Root layout
├── components/
│   ├── ui/                # shadcn/ui components
│   ├── chat.tsx           # Chat component
│   └── ...
├── hooks/
│   ├── use-chat.ts        # Chat functionality hook
│   └── ...
├── store/
│   ├── tier-store.ts      # Tier/quota state
│   ├── bot-store.ts       # Bot state
│   └── ...
└── lib/
    ├── utils.ts           # cn() helper
    └── customFetch.ts     # API client
```

---

## Frontend-Specific Patterns

### Pattern 1: Server vs Client Components

```tsx
// Server Component (default) - no "use client"
// Can fetch data, can't use hooks
export default async function Page() {
  const data = await fetchData();
  return <div>{data}</div>;
}

// Client Component - needs interactivity
"use client";
import { useState } from "react";

export function InteractiveComponent() {
  const [state, setState] = useState();
  return <button onClick={() => setState(...)}>Click</button>;
}
```

### Pattern 2: Zustand Store

```tsx
// store/example-store.ts
import { create } from "zustand";

interface ExampleState {
  items: Item[];
  fetchItems: () => Promise<void>;
}

export const useExampleStore = create<ExampleState>((set) => ({
  items: [],
  fetchItems: async () => {
    const items = await api.getItems();
    set({ items });
  },
}));

// Usage in component
"use client";
import { useExampleStore } from "@/store/example-store";

export function Component() {
  const { items, fetchItems } = useExampleStore();
  // ...
}
```

### Pattern 3: Custom Hook

```tsx
// hooks/use-example.ts
import { useState, useCallback } from "react";

export function useExample() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);
  
  const doAction = useCallback(async () => {
    setLoading(true);
    try {
      await someAction();
    } catch (e) {
      setError(e as Error);
    } finally {
      setLoading(false);
    }
  }, []);
  
  return { loading, error, doAction };
}
```

### Pattern 4: TailwindCSS with cn()

```tsx
import { cn } from "@/lib/utils";

interface Props {
  className?: string;
  variant?: "default" | "destructive";
}

export function Component({ className, variant = "default" }: Props) {
  return (
    <div className={cn(
      "base-classes px-4 py-2",
      variant === "destructive" && "bg-red-500",
      className
    )}>
      Content
    </div>
  );
}
```

---

## Code Reading Exercises

### Exercise 1: Read use-chat.ts
Open `frontend/hooks/use-chat.ts` and answer:
1. What state variables does this hook manage?
2. How does it handle streaming responses?
3. What happens when an error occurs?
4. How is the abort controller used?

### Exercise 2: Read Chat Component
Open `frontend/components/chat.tsx` and answer:
1. How are messages rendered?
2. How is the input handled?
3. What happens when the user sends a message?
4. How is loading state displayed?

### Exercise 3: Read Tier Store
Open `frontend/store/tier-store.ts` and answer:
1. What data does this store manage?
2. How are async actions implemented?
3. How would you use this store in a component?

---

## Checkpoints

After completing this track, you should be able to:

- [ ] Create a new page in the App Router
- [ ] Build a client component with local state
- [ ] Use an existing Zustand store
- [ ] Create a simple custom hook
- [ ] Style components with TailwindCSS
- [ ] Use shadcn/ui components correctly
- [ ] Read and understand existing frontend code

---

*Reference the [Generic Learning Prompt Template](../LEARNING_PROMPT_TEMPLATE.md) for detailed prompts*
