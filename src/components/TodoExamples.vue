<script setup lang="ts">
import TodoInput from './TodoInput.vue'
import TodoItem from './TodoItem.vue'
import TodoList from './TodoList.vue'
import TodoFilter from './TodoFilter.vue'
import TodoStats from './TodoStats.vue'

// Examples of different component states - no logic
</script>

<template>
  <div class="examples">
    <section class="examples__section">
      <h2 class="examples__title">TodoInput</h2>
      <TodoInput />
    </section>

    <section class="examples__section">
      <h2 class="examples__title">TodoItem - Different States</h2>
      <div class="examples__grid">
        <div>
          <h3 class="examples__subtitle">Default</h3>
          <TodoItem />
        </div>
        <div>
          <h3 class="examples__subtitle">Completed</h3>
          <TodoItem completed />
        </div>
        <div>
          <h3 class="examples__subtitle">Editing</h3>
          <TodoItem editing />
        </div>
      </div>
    </section>

    <section class="examples__section">
      <h2 class="examples__title">TodoList</h2>
      <TodoList />
    </section>

    <section class="examples__section">
      <h2 class="examples__title">TodoFilter - Different States</h2>
      <div class="examples__filters">
        <div>
          <h3 class="examples__subtitle">All (default)</h3>
          <TodoFilter />
        </div>
        <div>
          <h3 class="examples__subtitle">Active</h3>
          <TodoFilter active-filter="active" />
        </div>
        <div>
          <h3 class="examples__subtitle">Completed</h3>
          <TodoFilter active-filter="completed" />
        </div>
      </div>
    </section>

    <section class="examples__section">
      <h2 class="examples__title">TodoStats</h2>
      <TodoStats />
    </section>
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/tokens.scss';

.examples {
  max-width: 1200px;
  margin: 0 auto;
  padding: var(--spacing-2xl);
}

.examples__section {
  margin-bottom: var(--spacing-2xl);
  padding: var(--spacing-xl);
  background: var(--color-bg-primary);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border-primary);
}

.examples__title {
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-lg);
  padding-bottom: var(--spacing-md);
  border-bottom: 2px solid var(--color-border-primary);
}

.examples__subtitle {
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-secondary);
  margin-bottom: var(--spacing-md);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.examples__grid {
  display: grid;
  gap: var(--spacing-lg);
  grid-template-columns: 1fr;

  @media (min-width: 768px) {
    grid-template-columns: repeat(2, 1fr);
  }

  @media (min-width: 1024px) {
    grid-template-columns: repeat(3, 1fr);
  }
}

.examples__filters {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
  align-items: flex-start;
}
</style>
