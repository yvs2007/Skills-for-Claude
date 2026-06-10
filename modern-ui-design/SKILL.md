---
name: modern-ui-design
description: Master the art of building beautiful, accessible, responsive web UIs. This skill teaches Claude how to design and implement modern user interfaces using design systems, Tailwind CSS, component patterns, accessibility best practices, dark mode, animations, and mobile-first responsive design. Use this whenever building or improving UI/frontend for web applications—whether designing layouts, creating components, implementing design systems, or enhancing user experience with modern design principles and techniques.
---

# Modern UI Design for Web Applications

Modern UI design is the intersection of aesthetics, usability, and accessibility. This skill equips you to build web applications that are visually compelling, easy to use, and accessible to all users.

## Design System Fundamentals

A design system is the foundation for consistent, scalable UI. It reduces decision fatigue and ensures coherence across your application.

### Color Palettes

Define a primary color, secondary colors, and grays (neutral palette) for consistency:

```
Primary: #3B82F6 (blue)
Secondary: #8B5CF6 (purple)
Success: #10B981 (green)
Warning: #F59E0B (amber)
Error: #EF4444 (red)

Neutrals: #F9FAFB (50), #F3F4F6 (100), #E5E7EB (200), #D1D5DB (300), #9CA3AF (400), #6B7280 (500), #4B5563 (600), #374151 (700), #1F2937 (800), #111827 (900)
```

**Why:** A limited, intentional palette creates visual harmony and makes maintenance easier.

### Typography Scale

Use a modular scale for hierarchy (e.g., 1.25x multiplier):

```
Body: 16px (1rem) - Default
Small: 14px (0.875rem) - Secondary text, captions
Heading 6 (h6): 18px (1.125rem)
Heading 5 (h5): 22px (1.375rem)
Heading 4 (h4): 28px (1.75rem)
Heading 3 (h3): 35px (2.2rem)
Heading 2 (h2): 44px (2.75rem)
Heading 1 (h1): 55px (3.4375rem)
```

**Why:** Mathematical consistency in sizing creates visual rhythm and improves readability.

### Spacing System

Use increments of 4px or 8px for consistency:

```
xs: 4px (0.25rem)
sm: 8px (0.5rem)
md: 16px (1rem)
lg: 24px (1.5rem)
xl: 32px (2rem)
2xl: 48px (3rem)
3xl: 64px (4rem)
```

### Shadows & Depth

Layered shadows create visual hierarchy and depth:

```
sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05)
md: 0 4px 6px -1px rgba(0, 0, 0, 0.1)
lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1)
xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1)
```

## Tailwind CSS Best Practices

Tailwind's utility-first approach accelerates development while maintaining consistency.

### Core Principles

**1. Mobile-First Design:** Always start with mobile styles, then add breakpoints for larger screens.

```jsx
// Mobile first - these styles apply to all sizes
className="text-sm mb-4 p-2"

// Add breakpoint prefixes for larger screens
className="text-sm mb-4 p-2 md:text-base md:mb-6 md:p-4 lg:text-lg lg:mb-8 lg:p-6"
```

**2. Consistency Over Customization:** Use predefined values. Avoid arbitrary values.

```jsx
// Good - uses defined spacing
className="p-4 m-2 gap-6"

// Avoid - arbitrary values break consistency
className="p-[17px] m-[11px] gap-[23px]"
```

**3. Semantic Naming:** Use meaningful class combinations.

```jsx
// Good - clearly describes purpose
className="flex items-center justify-between px-4 py-3 bg-white rounded-lg shadow-md"

// Unclear
className="flex items-center justify-between px-4 py-3 bg-slate-50 rounded border border-gray-200"
```

### Common Tailwind Patterns

**Flex Centering:**
```jsx
className="flex items-center justify-center"  // Horizontally and vertically center
className="flex items-center justify-between" // Space between
className="flex flex-col items-start gap-4"   // Column layout with gap
```

**Responsive Grid:**
```jsx
className="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4"
```

**Button Variants:**
```jsx
// Primary
className="px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg transition-colors"

// Secondary (outline)
className="px-4 py-2 border border-gray-300 text-gray-700 hover:bg-gray-50 rounded-lg transition-colors"

// Tertiary (text only)
className="px-4 py-2 text-blue-500 hover:text-blue-600 hover:bg-blue-50 rounded-lg transition-colors"
```

## Component Design Patterns

Reusable components are the building blocks of scalable UI.

### Card Component

Cards organize content with clear visual boundaries:

```jsx
const Card = ({ children, className = "" }) => (
  <div className={`bg-white rounded-lg shadow-md p-6 border border-gray-200 hover:shadow-lg transition-shadow ${className}`}>
    {children}
  </div>
);

// Usage
<Card>
  <h3 className="text-lg font-semibold mb-2">Title</h3>
  <p className="text-gray-600">Content goes here</p>
</Card>
```

**Why:** Cards create visual separation and improve scannability.

### Modal Component

```jsx
const Modal = ({ isOpen, onClose, title, children }) => {
  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg shadow-xl p-6 max-w-md w-full mx-4">
        <div className="flex items-center justify-between mb-4">
          <h2 className="text-2xl font-bold">{title}</h2>
          <button onClick={onClose} className="text-gray-400 hover:text-gray-600">×</button>
        </div>
        {children}
      </div>
    </div>
  );
};
```

### Form Input with Validation

```jsx
const FormInput = ({ label, type = "text", error, ...props }) => (
  <div className="mb-4">
    <label className="block text-sm font-medium text-gray-700 mb-2">{label}</label>
    <input
      type={type}
      className={`w-full px-3 py-2 rounded-lg border transition-colors ${
        error
          ? "border-red-500 focus:ring-red-500 focus:border-transparent"
          : "border-gray-300 focus:ring-blue-500 focus:border-transparent"
      } focus:outline-none focus:ring-2`}
      {...props}
    />
    {error && <p className="text-red-500 text-sm mt-1">{error}</p>}
  </div>
);
```

### Navigation Bar

```jsx
const Navbar = () => (
  <nav className="bg-white shadow-md sticky top-0 z-40">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div className="flex justify-between items-center h-16">
        <h1 className="text-2xl font-bold text-blue-600">Logo</h1>
        <div className="flex gap-6">
          <a href="#" className="text-gray-700 hover:text-blue-600 transition-colors">Home</a>
          <a href="#" className="text-gray-700 hover:text-blue-600 transition-colors">About</a>
          <a href="#" className="text-gray-700 hover:text-blue-600 transition-colors">Contact</a>
        </div>
      </div>
    </div>
  </nav>
);
```

### Data Table

```jsx
const DataTable = ({ columns, data }) => (
  <div className="overflow-x-auto">
    <table className="min-w-full border-collapse">
      <thead>
        <tr className="bg-gray-100 border-b border-gray-300">
          {columns.map(col => (
            <th key={col} className="px-4 py-3 text-left text-sm font-semibold text-gray-700">
              {col}
            </th>
          ))}
        </tr>
      </thead>
      <tbody>
        {data.map((row, idx) => (
          <tr key={idx} className="border-b border-gray-200 hover:bg-gray-50 transition-colors">
            {columns.map(col => (
              <td key={col} className="px-4 py-3 text-sm text-gray-700">
                {row[col]}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  </div>
);
```

## Responsive Design: Mobile-First Approach

Design for mobile first, then enhance for larger screens.

### Tailwind Breakpoints

```
sm: 640px
md: 768px
lg: 1024px
xl: 1280px
2xl: 1536px
```

### Mobile-First Strategy

```jsx
// Mobile: 1 column, stacked
// Tablet (md): 2 columns
// Desktop (lg): 3 columns
className="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3"

// Mobile: full-width, larger padding
// Desktop: constrained width
className="w-full md:max-w-2xl mx-auto px-4 md:px-0"

// Mobile: hidden, shows on desktop
className="hidden lg:block"

// Mobile: shows, hides on desktop
className="lg:hidden"
```

### Fluid Layouts

```jsx
// Maintains aspect ratio at any size
className="aspect-video bg-gray-200 rounded-lg"

// Flexible typography
className="text-base sm:text-lg md:text-xl lg:text-2xl"

// Responsive padding
className="px-4 sm:px-6 md:px-8 lg:px-12"
```

## Accessibility (a11y)

Accessible design benefits everyone.

### ARIA Labels and Roles

```jsx
// For icon buttons, provide accessible name
<button aria-label="Close menu" onClick={handleClose}>
  <svg>...</svg>
</button>

// For live regions (updates announce to screen readers)
<div aria-live="polite" aria-atomic="true" className="sr-only">
  {statusMessage}
</div>

// For complex widgets
<div role="tablist">
  <button role="tab" aria-selected={true} aria-controls="panel-1">Tab 1</button>
  <div id="panel-1" role="tabpanel">Content</div>
</div>
```

### Keyboard Navigation

```jsx
// Ensure interactive elements are focusable
className="focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"

// Skip link for keyboard users
<a href="#main-content" className="sr-only focus:not-sr-only">
  Skip to main content
</a>
```

### Color Contrast

Always test color contrast with tools like WebAIM:

```
Text on background: Minimum 4.5:1 ratio for normal text, 3:1 for large text
```

### Screen Reader Helpers

```jsx
// Visually hidden but available to screen readers
const srOnly = "sr-only"; // Tailwind class
className="sr-only"

// Alternative text for images
<img src="chart.png" alt="Sales increased 25% in Q3 2024" />
```

## Dark Mode Implementation

Modern apps support both light and dark themes.

### Using Tailwind's Dark Mode

Enable in `tailwind.config.js`:

```js
module.exports = {
  darkMode: 'class', // or 'media'
  // ...
}
```

Then use `dark:` prefix:

```jsx
className="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100"

// For cards
className="bg-white dark:bg-gray-800 shadow-md dark:shadow-lg border border-gray-200 dark:border-gray-700"

// For inputs
className="bg-white dark:bg-gray-700 text-gray-900 dark:text-gray-100 border-gray-300 dark:border-gray-600"
```

### Context for Dark Mode

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

export const ThemeProvider = ({ children }) => {
  const [isDark, setIsDark] = useState(false);

  return (
    <ThemeContext.Provider value={{ isDark, setIsDark }}>
      <div className={isDark ? 'dark' : ''}>
        {children}
      </div>
    </ThemeContext.Provider>
  );
};

export const useTheme = () => useContext(ThemeContext);
```

## Micro-interactions and Animations

Subtle animations guide attention and enhance feedback.

### CSS Transitions (Tailwind)

```jsx
// Smooth color transition on hover
className="bg-blue-500 hover:bg-blue-600 transition-colors duration-200"

// Multiple properties
className="opacity-75 hover:opacity-100 scale-100 hover:scale-105 transition-all duration-300"

// Transform + shadow for elevation effect
className="transform hover:scale-105 shadow-md hover:shadow-xl transition-all duration-200"
```

### Framer Motion Basics

```jsx
import { motion } from 'framer-motion';

// Fade in on mount
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>

// Stagger children
<motion.ul layout>
  {items.map(item => (
    <motion.li
      key={item}
      initial={{ opacity: 0, x: -20 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: 20 }}
      transition={{ duration: 0.3 }}
    >
      {item}
    </motion.li>
  ))}
</motion.ul>

// Loading spinner
<motion.div
  animate={{ rotate: 360 }}
  transition={{ duration: 1, repeat: Infinity, ease: "linear" }}
  className="w-8 h-8 border-4 border-blue-500 border-t-transparent rounded-full"
/>
```

## Loading States, Skeletons, and Empty States

These patterns guide user perception of time.

### Skeleton Loader

```jsx
const SkeletonLoader = () => (
  <div className="bg-gray-200 rounded-lg p-6 space-y-4">
    <div className="h-4 bg-gray-300 rounded w-3/4 animate-pulse" />
    <div className="h-4 bg-gray-300 rounded w-1/2 animate-pulse" />
    <div className="h-10 bg-gray-300 rounded animate-pulse" />
  </div>
);
```

### Loading Spinner

```jsx
const LoadingSpinner = () => (
  <div className="flex items-center justify-center">
    <div className="animate-spin w-8 h-8 border-4 border-blue-500 border-t-transparent rounded-full" />
  </div>
);
```

### Empty State

```jsx
const EmptyState = ({ title, description, action }) => (
  <div className="flex flex-col items-center justify-center py-12 text-center">
    <svg className="w-16 h-16 text-gray-300 mb-4">
      {/* Empty state icon */}
    </svg>
    <h3 className="text-lg font-semibold text-gray-900 mb-2">{title}</h3>
    <p className="text-gray-600 mb-6">{description}</p>
    {action && <button className="px-4 py-2 bg-blue-500 text-white rounded-lg">{action}</button>}
  </div>
);
```

## Form UX

Well-designed forms improve conversion and user satisfaction.

### Validation Feedback

```jsx
const FormField = ({ label, value, onChange, error, required }) => (
  <div className="mb-6">
    <label className="block text-sm font-medium text-gray-700 mb-2">
      {label} {required && <span className="text-red-500">*</span>}
    </label>
    <input
      value={value}
      onChange={onChange}
      className={`w-full px-4 py-2 rounded-lg border-2 transition-colors ${
        error
          ? "border-red-500 bg-red-50 focus:border-red-500 focus:ring-red-200"
          : "border-gray-300 focus:border-blue-500 focus:ring-blue-200"
      } focus:outline-none focus:ring-2`}
    />
    {error && (
      <div className="mt-2 text-red-600 text-sm flex items-center gap-1">
        <span>⚠</span> {error}
      </div>
    )}
  </div>
);
```

### Field Groups with Helper Text

```jsx
const FormGroup = ({ label, helperText, children }) => (
  <fieldset className="mb-6">
    <legend className="text-sm font-medium text-gray-900 mb-2">{label}</legend>
    {children}
    {helperText && <p className="text-xs text-gray-500 mt-1">{helperText}</p>}
  </fieldset>
);
```

## Typography Hierarchy

Clear hierarchy guides users through content.

### Heading Hierarchy

```jsx
<h1 className="text-4xl font-bold text-gray-900 mb-4">Page Title</h1>
<h2 className="text-2xl font-bold text-gray-800 mb-3">Section Heading</h2>
<h3 className="text-xl font-semibold text-gray-700 mb-2">Subsection</h3>
<p className="text-base text-gray-600 leading-relaxed mb-4">Body text with adequate line-height for readability.</p>
<p className="text-sm text-gray-500">Small text for secondary information.</p>
```

### Font Weights and Sizes

```
Headline: 2.75rem (44px), font-bold (700)
Subheading: 1.5rem (24px), font-semibold (600)
Body: 1rem (16px), font-normal (400)
Caption: 0.875rem (14px), font-normal (400), muted color
```

## Whitespace and Visual Hierarchy

Whitespace is not empty space—it's a design element.

### Breathing Room

```jsx
// Use consistent spacing
className="mb-4"    // Between elements
className="gap-6"   // Between flex/grid items
className="p-6"     // Internal padding
className="mt-8"    // Section spacing
```

### Content Width

```jsx
// Constrain text for readability (optimal line length: 45-75 characters)
className="max-w-prose mx-auto px-4"

// Or use wider constraint for layouts
className="max-w-7xl mx-auto"
```

## Icon Usage

Icons communicate visually and reduce cognitive load.

### Popular Icon Libraries

- **Heroicons** (Tailwind's official): Clean, consistent
- **Lucide**: Modern, extensive icon set
- **Feather**: Minimal, beautiful icons

```jsx
import { ShoppingCart, Menu, X } from 'lucide-react';

<button className="p-2 hover:bg-gray-100 rounded-lg transition-colors">
  <ShoppingCart className="w-6 h-6" />
</button>

// Icon button with label
<button className="flex items-center gap-2 px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition-colors">
  <ShoppingCart className="w-5 h-5" />
  Add to Cart
</button>
```

## Modern Design Trends

### Glassmorphism

Frosted glass effect with backdrop blur:

```jsx
className="bg-white/30 dark:bg-gray-800/30 backdrop-blur-md border border-white/20 rounded-xl shadow-lg"
```

### Gradients

Subtle gradients add depth:

```jsx
className="bg-gradient-to-r from-blue-500 via-purple-500 to-pink-500"
className="bg-gradient-to-br from-gray-50 to-gray-100 dark:from-gray-900 dark:to-gray-800"
```

### Rounded Corners

Modern apps use generous border radius:

```jsx
className="rounded-xl"  // 12px
className="rounded-2xl" // 16px
```

## Color Theory for Developers

### Complementary Colors

Opposite colors on the color wheel create high contrast and visual interest.

### Analogous Colors

Colors next to each other feel harmonious and cohesive.

### Color Psychology

- **Blue**: Trust, calm, professional
- **Red**: Energy, urgency, passion
- **Green**: Growth, health, balance
- **Yellow**: Optimism, caution
- **Purple**: Creativity, luxury

Use primary colors sparingly; let them guide attention.

---

## Checklist for Modern UI Design

- [ ] Design system defined (colors, typography, spacing, shadows)
- [ ] Mobile-first responsive design implemented
- [ ] Color contrast meets WCAG AA standards (4.5:1 minimum)
- [ ] Keyboard navigation fully supported
- [ ] ARIA labels present on interactive elements
- [ ] Loading states, empty states defined
- [ ] Dark mode implemented
- [ ] Animations purposeful and not excessive
- [ ] Whitespace used intentionally
- [ ] Typography hierarchy clear
- [ ] Components are reusable and well-documented
- [ ] Tested on actual devices and browsers
