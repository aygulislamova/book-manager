<template>

  <div class="app">

    <header>
      <h1>Менеджер книг</h1>
      <p>Управляй своей библиотекой</p>
    </header>

    <main>

      <AddBookForm
        @add-book="addBook"
      />

      <BookFilters
        v-model:searchQuery="searchQuery"
        v-model:filter="currentFilter"
        :books="books"
      />

      <div
        v-if="filteredBooks.length === 0"
        class="empty-state"
      >
        <p>Книги не найдены</p>
      </div>

      <div v-else>

        <BookCard
          v-for="book in filteredBooks"
          :key="book.id"
          :book="book"
          @toggle="toggleBook(book.id)"
          @delete="deleteBook(book.id)"
          @rate="rateBook(book.id, $event)"
          @favorite="toggleFavorite(book.id)"
        />

      </div>

    </main>

  </div>

</template>

<script setup>

import { ref, computed, watch } from 'vue'

import AddBookForm from './components/AddBookForm.vue'
import BookFilters from './components/BookFilters.vue'
import BookCard from './components/BookCard.vue'


const books = ref([])


const savedBooks = localStorage.getItem('books')

if (savedBooks) {
  books.value = JSON.parse(savedBooks)
}


const currentFilter = ref('all')

const searchQuery = ref('')


watch(
  books,
  (newBooks) => {
    localStorage.setItem(
      'books',
      JSON.stringify(newBooks)
    )
  },
  { deep: true }
)



const addBook = (bookData) => {

  const newBook = {
    id: Date.now(),
    ...bookData,
    completed: false,
    rating: 0,
    favorite: false
  }

  books.value.push(newBook)

}



const toggleBook = (id) => {

  const book =
    books.value.find(
      b => b.id === id
    )

  if (book) {

    book.completed =
      !book.completed

    if (!book.completed) {
      book.rating = 0
    }

  }

}



const rateBook = (id, rating) => {

  const book =
    books.value.find(
      b => b.id === id
    )

  if (book && book.completed) {
    book.rating = rating
  }

}



const deleteBook = (id) => {

  if (confirm('Удалить книгу?')) {

    books.value =
      books.value.filter(
        b => b.id !== id
      )

  }

}



const toggleFavorite = (id) => {

  const book =
    books.value.find(
      b => b.id === id
    )

  if (book) {
    book.favorite = !book.favorite
  }

}



const filteredBooks = computed(() => {

  return books.value

    .filter(book => {

      if (currentFilter.value === 'unread')
        return !book.completed

      if (currentFilter.value === 'read')
        return book.completed

      return true

    })

    .filter(book => {

      if (!searchQuery.value)
        return true

      const q =
        searchQuery.value
          .toLowerCase()

      return (
        book.title
          .toLowerCase()
          .includes(q)
        ||
        book.author
          .toLowerCase()
          .includes(q)
      )

    })

})

</script>

<style>

body {
  font-family: Arial;
  background: #f0f2f5;
}

.app {
  max-width: 800px;
  margin: auto;
  padding: 20px;
}

header {
  text-align: center;
  margin-bottom: 20px;
}

main {
  background: white;
  padding: 20px;
}

.empty-state {
  text-align: center;
  color: gray;
}

</style>