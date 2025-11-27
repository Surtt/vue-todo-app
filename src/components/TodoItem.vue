<script setup lang="ts">
import { ref } from 'vue';

export type Todo = {
  id: number;
  todoName: string;
  completed?: boolean;
};

const emit = defineEmits<{
  toggle: [id: number],
  update: [id: number, todoName: string],
  delete: [id: number]
}>();

const props = withDefaults(defineProps<Todo>(), {
  completed: false,
});

const editedName = ref('')

const isEditing = ref(false)

const startEdit = () => {
  editedName.value = props.todoName
  isEditing.value = true
}

const cancelEdit = () => {
  isEditing.value = false
}

const toggleCompleted = () => {
  emit('toggle', props.id)
}

const updateTodo = (newName: string) => {
  emit('update', props.id, newName)
}

const deleteTodo = () => {
  emit('delete', props.id)
}

const saveEdit = () => {
  if (editedName.value.trim()) {
    updateTodo(editedName.value.trim());
    cancelEdit();
  }
}
</script>

<template>
  <div class="todo-item" :class="{
    'todo-item--completed': completed, 'todo-item--editing':
      isEditing
  }">
    <div v-if="!isEditing" class="todo-item__view">
      <button @click="toggleCompleted" class="todo-item__checkbox"
        :class="{ 'todo-item__checkbox--checked': completed }" type="button" aria-label="Toggle todo">
        <svg v-if="completed" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none"
          stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="20 6 9 17 4 12"></polyline>
        </svg>
      </button>

      <label class="todo-item__label">
        <span class="todo-item__text">{{ todoName }}</span>
      </label>

      <div class="todo-item__actions">
        <button @click="startEdit" class="todo-item__action todo-item__action--edit" type="button"
          aria-label="Edit todo">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none"
            stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path>
            <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path>
          </svg>
        </button>
        <button @click="deleteTodo" class="todo-item__action todo-item__action--delete" type="button"
          aria-label="Delete todo">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none"
            stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="3 6 5 6 21 6"></polyline>
            <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
          </svg>
        </button>
      </div>
    </div>

    <div v-else class="todo-item__edit">
      <input v-model="editedName" type="text" class="todo-item__input" />
      <div class="todo-item__edit-actions">
        <button @click="saveEdit" class="todo-item__edit-action todo-item__edit-action--save" type="button">
          Save
        </button>
        <button @click="cancelEdit" class="todo-item__edit-action todo-item__edit-action--cancel" type="button">
          Cancel
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/tokens.scss';

.todo-item {
  padding: var(--spacing-md);
  background: var(--color-bg-primary);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-md);
  transition: all var(--transition-fast);

  &:hover {
    border-color: var(--color-border-secondary);
    box-shadow: var(--shadow-sm);
  }

  &--completed {
    opacity: 0.6;
  }
}

.todo-item__view {
  @include flex-between;
  gap: var(--spacing-md);
}

.todo-item__checkbox {
  @include button-reset;
  @include flex-center;
  width: 1.5rem;
  height: 1.5rem;
  border: 2px solid var(--color-border-secondary);
  border-radius: var(--radius-sm);
  flex-shrink: 0;
  transition: all var(--transition-fast);

  &:hover {
    border-color: var(--color-primary);
    background: var(--color-bg-hover);
  }

  &:focus-visible {
    @include focus-ring;
  }

  &--checked {
    background: var(--color-primary);
    border-color: var(--color-primary);
    color: var(--color-text-inverse);
  }
}

.todo-item__label {
  flex: 1;
  cursor: pointer;
  user-select: none;
}

.todo-item__text {
  font-size: var(--font-size-base);
  color: var(--color-text-primary);
  line-height: var(--line-height-normal);

  .todo-item--completed & {
    text-decoration: line-through;
    color: var(--color-text-secondary);
  }
}

.todo-item__actions {
  display: flex;
  gap: var(--spacing-xs);
  opacity: 0;
  transition: opacity var(--transition-fast);

  .todo-item:hover & {
    opacity: 1;
  }
}

.todo-item__action {
  @include button-reset;
  @include flex-center;
  width: 2rem;
  height: 2rem;
  border-radius: var(--radius-sm);
  color: var(--color-text-secondary);
  transition: all var(--transition-fast);

  &:hover {
    background: var(--color-bg-hover);
  }

  &:focus-visible {
    @include focus-ring;
  }

  &--edit:hover {
    color: var(--color-info);
  }

  &--delete:hover {
    color: var(--color-danger);
  }
}

.todo-item__edit {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.todo-item__input {
  @include input-reset;
  width: 100%;
  padding: var(--spacing-sm) var(--spacing-md);
  font-size: var(--font-size-base);
  background: var(--color-bg-secondary);
  border: 2px solid var(--color-border-primary);
  border-radius: var(--radius-sm);
  color: var(--color-text-primary);
  transition: border-color var(--transition-fast);

  &:focus {
    outline: none;
    border-color: var(--color-border-focus);
  }
}

.todo-item__edit-actions {
  display: flex;
  gap: var(--spacing-sm);
  justify-content: flex-end;
}

.todo-item__edit-action {
  @include button-reset;
  padding: var(--spacing-xs) var(--spacing-md);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  border-radius: var(--radius-sm);
  transition: all var(--transition-fast);

  &:focus-visible {
    @include focus-ring;
  }

  &--save {
    background: var(--color-primary);
    color: var(--color-text-inverse);

    &:hover {
      background: var(--color-primary-hover);
    }

    &:active {
      background: var(--color-primary-active);
    }
  }

  &--cancel {
    background: var(--color-bg-tertiary);
    color: var(--color-text-primary);

    &:hover {
      background: var(--color-bg-hover);
    }
  }
}
</style>
