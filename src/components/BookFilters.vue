<template>

  <div class="filters">

    <div class="search">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Поиск по названию или автору..."
      />
    </div>

    <div class="filter-buttons">

      <button
        v-for="option in filterOptions"
        :key="option.value"
        @click="$emit('update:filter', option.value)"
        :class="['filter-btn', { active: filter === option.value }]"
      >
        {{ option.label }}
      </button>

    </div>

    <div class="stats">
      <p>
        Всего: {{ total }} |
        Прочитано: {{ completed }} |
        Осталось: {{ total - completed }}
      </p>
    </div>

  </div>

</template>

<script setup>

import { computed } from 'vue'

const props = defineProps([
  'filter',
  'books'
])

defineEmits(['update:filter'])

const searchQuery = defineModel('searchQuery')

const filterOptions = [
  { value: 'all', label: 'Все' },
  { value: 'unread', label: 'Непрочитанные' },
  { value: 'read', label: 'Прочитанные' }
]

const total = computed(() => props.books.length)

const completed = computed(() =>
  props.books.filter(b => b.completed).length
)

</script>

<style scoped>

.filters {
  background: white;
  padding: 20px;
  margin-bottom: 20px;
}

.search {
  margin-bottom: 15px;
}

.search input {
  width: 100%;
  padding: 10px;
}

.filter-buttons {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.filter-btn {
  padding: 8px 16px;
  border: 1px solid #ccc;
  cursor: pointer;
}

.filter-btn.active {
  background: #4CAF50;
  color: white;
}

.stats {
  color: #666;
}

</style>