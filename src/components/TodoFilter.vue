<script setup lang="ts">
// No logic - pure UI component with props for active filter
defineProps<{
  activeFilter?: 'all' | 'active' | 'completed'
}>()

const emit = defineEmits<{ updateFilter: [filter: 'all' | 'active' | 'completed'] }>()
</script>

<template>
  <div class="todo-filter">
    <button @click="emit('updateFilter', 'all')" class="todo-filter__button"
      :class="{ 'todo-filter__button--active': activeFilter === 'all' || !activeFilter }" type="button">
      All
    </button>
    <button @click="emit('updateFilter', 'active')" class="todo-filter__button"
      :class="{ 'todo-filter__button--active': activeFilter === 'active' }" type="button">
      Active
    </button>
    <button @click="emit('updateFilter', 'completed')" class="todo-filter__button"
      :class="{ 'todo-filter__button--active': activeFilter === 'completed' }" type="button">
      Completed
    </button>
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/tokens.scss';

.todo-filter {
  display: inline-flex;
  gap: var(--spacing-xs);
  padding: var(--spacing-xs);
  background: var(--color-bg-secondary);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border-primary);
}

.todo-filter__button {
  @include button-reset;
  padding: var(--spacing-sm) var(--spacing-md);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-secondary);
  border-radius: var(--radius-sm);
  transition: all var(--transition-fast);
  white-space: nowrap;

  &:hover {
    background: var(--color-bg-hover);
    color: var(--color-text-primary);
  }

  &:focus-visible {
    @include focus-ring;
  }

  &--active {
    background: var(--color-primary);
    color: var(--color-text-inverse);

    &:hover {
      background: var(--color-primary-hover);
      color: var(--color-text-inverse);
    }
  }
}
</style>
