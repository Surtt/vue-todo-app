<script setup lang="ts">
import TodoInput from './TodoInput.vue'
import TodoList from './TodoList.vue'
import TodoFilter from './TodoFilter.vue'
import TodoStats from './TodoStats.vue'
import { computed, ref } from 'vue';
import type { Todo } from './TodoItem.vue';

const todos = ref<Todo[]>([]);
const currentFilter = ref<'all' | 'active' | 'completed'>('all');
let nextId = 1;
const handleAddTodo = (newTodo: Omit<Todo, 'id'>) => {
  todos.value.push({
    ...newTodo,
    id: nextId++,
  });
}

const handleToggleTodo = (id: number) => {
  const todo = todos.value.find((t) => t.id === id)
  if (todo) todo.completed = !todo.completed;
}

const handleDeleteTodo = (id: number) => {
  todos.value = todos.value.filter((t) => t.id !== id)
}

const handleUpdateTodo = (id: number, todoName: string) => {
  const todo = todos.value.find((t) => t.id === id);
  if (todo) todo.todoName = todoName;
}

const filteredTodos = computed(() => {
  if (currentFilter.value === 'active') {
    return todos.value.filter((todo) => !todo.completed)
  }

  if (currentFilter.value === 'completed') {
    return todos.value.filter((todo) => todo.completed)
  }

  return todos.value
})

const totalTodos = computed(() => todos.value.length)
const activeTodos = computed(() => todos.value.filter((t) => !t.completed).length)
const completedTodos = computed(() => todos.value.filter((t) => t.completed).length)

const handleClearCompleted = () => {
  todos.value = todos.value.filter((t) => !t.completed)
}
</script>

<template>
  <div class="todo-app">
    <header class="todo-app__header">
      <h1 class="todo-app__title">
        <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none"
          stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="todo-app__icon">
          <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
          <polyline points="14 2 14 8 20 8"></polyline>
          <line x1="16" y1="13" x2="8" y2="13"></line>
          <line x1="16" y1="17" x2="8" y2="17"></line>
          <polyline points="10 9 9 9 8 9"></polyline>
        </svg>
        Todo App
      </h1>
      <p class="todo-app__subtitle">Stay organized and productive</p>
    </header>

    <div class="todo-app__input-wrapper">
      <TodoInput @addTodo="handleAddTodo" />
    </div>

    <div class="todo-app__controls">
      <TodoFilter :active-filter="currentFilter" @updateFilter="currentFilter = $event" />
    </div>

    <div class="todo-app__content">
      <TodoList :todos="filteredTodos" @toggle="handleToggleTodo" @update="handleUpdateTodo"
        @delete="handleDeleteTodo" />
    </div>

    <footer class="todo-app__footer">
      <TodoStats :total="totalTodos" :active="activeTodos" :completed="completedTodos" @clear="handleClearCompleted" />
    </footer>
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/tokens.scss';

.todo-app {
  width: 100%;
  max-width: 48rem;
  margin: 0 auto;
  padding: var(--spacing-xl);
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
}

.todo-app__header {
  text-align: center;
  padding-bottom: var(--spacing-lg);
  border-bottom: 2px solid var(--color-border-primary);
}

.todo-app__title {
  @include flex-center;
  gap: var(--spacing-md);
  font-size: var(--font-size-3xl);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-primary);
  margin: 0;
  margin-bottom: var(--spacing-sm);
}

.todo-app__icon {
  color: var(--color-primary);
}

.todo-app__subtitle {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
  margin: 0;
}

.todo-app__input-wrapper {
  animation: slideDown var(--transition-base);
}

.todo-app__controls {
  display: flex;
  justify-content: center;
  align-items: center;
}

.todo-app__content {
  min-height: 300px;
  animation: fadeIn var(--transition-slow);
}

.todo-app__footer {
  animation: slideUp var(--transition-base);
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .todo-app {
    padding: var(--spacing-md);
  }

  .todo-app__title {
    font-size: var(--font-size-2xl);
  }
}

@media (max-width: 640px) {
  .todo-app {
    padding: var(--spacing-sm);
    gap: var(--spacing-md);
  }

  .todo-app__header {
    padding-bottom: var(--spacing-md);
  }

  .todo-app__title {
    font-size: var(--font-size-xl);
    flex-direction: column;
    gap: var(--spacing-sm);
  }
}
</style>
