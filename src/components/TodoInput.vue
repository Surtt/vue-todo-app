<script setup lang="ts">
import { ref } from 'vue';
import type { Todo } from './TodoItem.vue';

const todoText = ref('');

const emit = defineEmits<{ addTodo: [todo: Omit<Todo, 'id'>] }>()
const addTodo = () => {
  const text = todoText.value.trim();
  if (!text) return;
  emit('addTodo', { todoName: text });
  todoText.value = '';
};
</script>

<template>
  <div class="todo-input">
    <input v-model="todoText" type="text" class="todo-input__field" placeholder="What needs to be done?"
      autocomplete="off" />
    <button @click="addTodo" class="todo-input__button" type="button" aria-label="Add todo">
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none"
        stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <line x1="12" y1="5" x2="12" y2="19"></line>
        <line x1="5" y1="12" x2="19" y2="12"></line>
      </svg>
    </button>
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/tokens.scss';

.todo-input {
  @include flex-between;
  gap: var(--spacing-sm);
  padding: var(--spacing-md);
  background: var(--color-bg-primary);
  border: 2px solid var(--color-border-primary);
  border-radius: var(--radius-lg);
  transition: border-color var(--transition-fast);

  &:focus-within {
    border-color: var(--color-border-focus);
  }
}

.todo-input__field {
  @include input-reset;
  flex: 1;
  font-size: var(--font-size-lg);
  color: var(--color-text-primary);

  &:focus {
    outline: none;
  }
}

.todo-input__button {
  @include button-reset;
  @include flex-center;
  width: 2.5rem;
  height: 2.5rem;
  background: var(--color-primary);
  color: var(--color-text-inverse);
  border-radius: var(--radius-md);
  transition: all var(--transition-fast);
  flex-shrink: 0;

  &:hover {
    background: var(--color-primary-hover);
    transform: scale(1.05);
  }

  &:active {
    background: var(--color-primary-active);
    transform: scale(0.98);
  }

  &:focus-visible {
    @include focus-ring;
  }
}
</style>
