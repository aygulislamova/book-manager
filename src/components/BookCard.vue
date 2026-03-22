<template>

  <div
    class="book-card"
    :class="{ completed: book.completed }"
  >

    <div class="book-info">

      <h3>
        {{ book.title }}
        <span v-if="book.favorite">⭐</span>
      </h3>

      <p class="author">
        {{ book.author }}
      </p>

      <span class="genre">
        {{ book.genre }}
      </span>

    </div>


    <div class="book-actions">

      <div
        v-if="book.completed"
        class="rating"
      >

        <span
          v-for="star in 5"
          :key="star"
          @click="$emit('rate', star)"
        >
          {{ star <= book.rating ? '★' : '☆' }}
        </span>

      </div>


      <button
        @click="$emit('toggle')"
        class="btn"
      >
        {{ book.completed
          ? 'Прочитано'
          : 'Отметить'
        }}
      </button>


      <button
        @click="$emit('favorite')"
        class="btn"
      >
        {{ book.favorite ? '★' : '☆' }}
      </button>


      <button
        @click="$emit('delete')"
        class="btn"
      >
        ✕
      </button>


    </div>

  </div>

</template>


<script setup>

defineProps(['book'])

defineEmits([
  'toggle',
  'delete',
  'rate',
  'favorite'
])

</script>


<style scoped>

.book-card {
  background: white;
  padding: 10px;
  margin-bottom: 10px;
  display: flex;
  justify-content: space-between;
}

.completed {
  opacity: 0.6;
}

.book-actions {
  display: flex;
  gap: 5px;
}

.rating span {
  cursor: pointer;
}

.btn {
  padding: 5px;
  cursor: pointer;
}

</style>