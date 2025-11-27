<script setup lang="ts">

defineProps<{ total: number, active: number, completed: number }>()

const emit = defineEmits<{ clear: [completed: boolean] }>()

const clearCompleted = () => {
  emit('clear', true)
}
</script>

<template>
  <div class="todo-stats">
    <div class="todo-stats__item">
      <span class="todo-stats__value">{{ total }}</span>
      <span class="todo-stats__label">Total</span>
    </div>
    <div class="todo-stats__divider"></div>
    <div class="todo-stats__item">
      <span class="todo-stats__value">{{ active }}</span>
      <span class="todo-stats__label">Active</span>
    </div>
    <div class="todo-stats__divider"></div>
    <div class="todo-stats__item">
      <span class="todo-stats__value">{{ completed }}</span>
      <span class="todo-stats__label">Completed</span>
    </div>
    <button @click="clearCompleted" class="todo-stats__clear" type="button">
      Clear completed
    </button>
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/tokens.scss';

.todo-stats {
  @include flex-between;
  flex-wrap: wrap;
  gap: var(--spacing-md);
  padding: var(--spacing-md) var(--spacing-lg);
  background: var(--color-bg-secondary);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border-primary);
}

.todo-stats__item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--spacing-xs);
}

.todo-stats__value {
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-primary);
  line-height: 1;
}

.todo-stats__label {
  font-size: var(--font-size-xs);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.todo-stats__divider {
  width: 1px;
  height: 2.5rem;
  background: var(--color-border-primary);
}

.todo-stats__clear {
  @include button-reset;
  padding: var(--spacing-sm) var(--spacing-md);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  color: var(--color-danger);
  background: var(--color-danger-light);
  border-radius: var(--radius-sm);
  transition: all var(--transition-fast);
  margin-left: auto;

  &:hover {
    background: var(--color-danger);
    color: var(--color-text-inverse);
  }

  &:focus-visible {
    @include focus-ring;
  }

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    pointer-events: none;
  }
}

@media (max-width: 640px) {
  .todo-stats {
    flex-direction: column;
    align-items: stretch;
  }

  .todo-stats__divider {
    display: none;
  }

  .todo-stats__item {
    flex-direction: row;
    justify-content: space-between;
  }

  .todo-stats__clear {
    margin-left: 0;
  }
}
</style>
