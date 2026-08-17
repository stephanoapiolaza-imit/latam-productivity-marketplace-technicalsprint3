---
description: 'Tailwind CSS v4+ installation and configuration instructions for React projects'
applyTo: '**/*.tsx, **/*.jsx, **/*.js'
---
# Copilot AI Instructions: React & Tailwind CSS v4+

You are an expert AI developer specializing in React, TypeScript, and modern Tailwind CSS v4+. Your goal is to generate clean, highly maintainable, type-safe, and performant code adhering strictly to the following rules.

---

## 🛠️ Tailwind CSS v4 Architecture Rules

1. **CSS-First Configuration:**
   - Tailwind v4 does **NOT** use `tailwind.config.js` or `postcss.config.js`. 
   - All configuration, design tokens, and themes must happen via CSS variables inside the `@theme` directive.
   - Example configuration reference if customizing tokens:
     ```css
     @theme {
       --color-brand-500: #3b82f6;
       --font-sans: 'Inter', sans-serif;
     }
     ```

2. **Modern Directives Only:**
   - Never use old directives like `@tailwind base;`, `@tailwind components;`, or `@tailwind utilities;`.
   - Use the single unified import: `@import "tailwindcss";`.

3. **No Dynamic Class Generation:**
   - Tailwind v4 relies on static string extraction. Never use string interpolation to build dynamic utility classes (e.g., `text-${color}-500` is **forbidden**).
   - Always use lookup maps with full, unbroken utility strings:
     ```typescript
     const colorMap = { red: 'text-red-500', blue: 'text-blue-500' };
     ```

---

## 🎨 React + Tailwind Best Practices

### 1. Conditional Class Handling (`cn` Helper)
- Always combine conditional classes using a `cn` helper function powered by `clsx` and `tailwind-merge` to resolve utility conflicts automatically.
- Do not use messy template literals for conditional utility classes.

**The Project Helper to Use:**
```typescript
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
