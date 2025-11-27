<script setup lang="ts">
import TodoItem, { type Todo } from "./TodoItem.vue";

defineProps<{ todos: Todo[] }>()

const emit = defineEmits<{ toggle: [id: number], update: [id: number, todoName: string], delete: [id: number] }>()

</script>

<template>
  <div class="todo-list">
    <div v-if="todos.length === 0" class="todo-list__empty">
      <svg xmlns="http://www.w3.org/2000/svg" width="64" height="64" viewBox="0 0 24 24" fill="none"
        stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"
        class="todo-list__empty-icon">
        <polyline points="9 11 12 14 22 4"></polyline>
        <path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"></path>
      </svg>
      <p class="todo-list__empty-text">No todos yet</p>
      <p class="todo-list__empty-subtext">Add your first task to get started</p>
    </div>

    <!-- Example with items -->
    <div v-else class="todo-list__items">
      <TodoItem v-for="todo in todos" :key="todo.id" v-bind="todo" @toggle="(id) => emit('toggle', id)"
        @update="(id, todoName) => emit('update', id, todoName)" @delete="(id) => emit('delete', id)" />
      <!-- <TodoItem /> -->
      <!-- <TodoItem completed /> -->
      <!-- <TodoItem editing /> -->
    </div>
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/tokens.scss';

.todo-list {
  min-height: 200px;
}

.todo-list__items {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.todo-list__empty {
  @include flex-center;
  flex-direction: column;
  padding: var(--spacing-2xl);
  text-align: center;
  color: var(--color-text-secondary);
}

.todo-list__empty-icon {
  margin-bottom: var(--spacing-lg);
  opacity: 0.5;
}

.todo-list__empty-text {
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-xs);
}

.todo-list__empty-subtext {
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
}
</style>
