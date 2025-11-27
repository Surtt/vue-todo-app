# Todo App Components

Pure UI components for a todo application built with Vue 3, TypeScript, and SCSS. All components are presentational only - no business logic included.

## Design System

All styling uses design tokens defined in `src/assets/tokens.scss`:
- **CSS Custom Properties** for colors, spacing, typography, etc.
- **SCSS mixins** for common patterns (flex layouts, focus rings, button/input resets)
- **Dark mode support** via `prefers-color-scheme`
- **Responsive design** with mobile-first approach

## Components

### TodoApp
Main container component that brings together all other components.

**Usage:**
```vue
<TodoApp />
```

**Features:**
- Responsive layout
- Animated sections
- Centered header with icon
- Organized sections for input, filters, list, and stats

---

### TodoInput
Input field with an add button for creating new todos.

**Usage:**
```vue
<TodoInput />
```

**Features:**
- Large input field with placeholder
- Primary action button with plus icon
- Focus state with border highlight
- Hover/active animations on button

---

### TodoItem
Individual todo list item with checkbox, text, and action buttons.

**Props:**
- `completed?: boolean` - Shows completed state (strike-through, reduced opacity)
- `editing?: boolean` - Switches to edit mode with input and save/cancel buttons

**Usage:**
```vue
<TodoItem />
<TodoItem completed />
<TodoItem editing />
```

**Features:**
- Custom checkbox with checkmark icon
- Edit and delete buttons (visible on hover)
- Edit mode with inline input
- Smooth transitions for all states
- Different hover states for action buttons

---

### TodoList
Container for todo items with empty state.

**Usage:**
```vue
<TodoList />
```

**Features:**
- Empty state with icon and helpful message
- Flexible gap between items
- Minimal styling to let TodoItem shine

**Note:** Currently shows empty state by default. Uncomment the example items section to see sample TodoItem components.

---

### TodoFilter
Filter buttons for viewing all, active, or completed todos.

**Props:**
- `activeFilter?: 'all' | 'active' | 'completed'` - Currently active filter (default: 'all')

**Usage:**
```vue
<TodoFilter />
<TodoFilter active-filter="active" />
<TodoFilter active-filter="completed" />
```

**Features:**
- Three filter options in a button group
- Active state with primary color
- Hover states for inactive buttons
- Compact, pill-shaped design

---

### TodoStats
Statistics display showing todo counts and clear completed button.

**Usage:**
```vue
<TodoStats />
```

**Features:**
- Three stat cards: Total, Active, Completed
- Visual dividers between stats
- "Clear completed" button with danger styling
- Fully responsive (switches to vertical layout on mobile)
- Disabled state for clear button

---

## Styling Architecture

### Tokens (`src/assets/tokens.scss`)
- **Colors**: Primary, text, background, border, status colors
- **Spacing**: XS to 2XL (4px to 48px)
- **Typography**: Font sizes, weights, line heights
- **Border radius**: SM to full (rounded)
- **Shadows**: Elevation levels
- **Transitions**: Fast, base, slow durations
- **Z-index**: Layering system

### Mixins
- `@include flex-center` - Center items horizontally and vertically
- `@include flex-between` - Space-between layout with vertical centering
- `@include truncate` - Single-line text with ellipsis
- `@include focus-ring` - Consistent focus outline
- `@include button-reset` - Remove default button styles
- `@include input-reset` - Remove default input styles

### Base Styles (`src/assets/base.scss`)
- CSS reset
- Typography defaults
- Focus styles
- Custom scrollbar (webkit)
- Selection colors

## Example Implementation

To see all components in action, update `src/App.vue`:

```vue
<script setup lang="ts">
import TodoApp from './components/TodoApp.vue'
</script>

<template>
  <TodoApp />
</template>
```

Then run:
```bash
pnpm dev
```

## Dark Mode

Dark mode is automatically enabled based on system preferences (`prefers-color-scheme: dark`). The design tokens file includes dark mode overrides for:
- Text colors
- Background colors
- Border colors

## Responsive Breakpoints

- **Mobile**: < 640px
- **Tablet**: 640px - 768px
- **Desktop**: > 768px
- **Large Desktop**: > 1024px

Components adapt their layout and sizing at these breakpoints.

## Browser Support

Modern browsers with support for:
- CSS Custom Properties
- CSS Grid & Flexbox
- CSS Transitions & Animations
- ES6+ JavaScript
