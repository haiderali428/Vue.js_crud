<template>
  <div class="crud-container">
    <!-- Book Form -->
    <form @submit.prevent="editIndex === null ? addBook() : updateBook()">
      <input v-model="bookForm.name" placeholder="Book Name" required />
      <input v-model="bookForm.author" placeholder="Author Name" required />
      <input
        v-model.number="bookForm.price"
        type="number"
        placeholder="Price"
        required
      />
      <button type="submit">
        {{ editIndex === null ? "Add Book" : "Update Book" }}
      </button>
    </form>

    <!-- Books Table -->
    <table>
      <thead>
        <tr>
          <th>#</th>
          <th>Book Name</th>
          <th>Author</th>
          <th>Price ($)</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(book, index) in books" :key="index">
          <td>{{ index + 1 }}</td>
          <td>{{ book.name }}</td>
          <td>{{ book.author }}</td>
          <td>{{ book.price }}</td>
          <td>
            <button @click="editBook(index)">Edit</button>
            <button @click="deleteBook(index)">Delete</button>
          </td>
        </tr>
        <tr v-if="books.length === 0">
          <td colspan="5">No books added yet</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";

// Book list
const books = ref([]);

// Form data
const bookForm = ref({
  name: "",
  author: "",
  price: "",
});

// Track which book is being edited
const editIndex = ref(null);


onMounted(() => {
  const savedBooks = localStorage.getItem("books");
  if (savedBooks) {
    books.value = JSON.parse(savedBooks);
  }
});


watch(
  books,
  (newBooks) => {
    localStorage.setItem("books", JSON.stringify(newBooks));
  },
  { deep: true }
);

function resetForm() {
  bookForm.value = { name: "", author: "", price: "" };
  editIndex.value = null;
}

// Add new book
function addBook() {
  books.value.push({ ...bookForm.value });
  resetForm();
}

// Edit book
function editBook(index) {
  editIndex.value = index;
  bookForm.value = { ...books.value[index] };
}

// Update book
function updateBook() {
  books.value[editIndex.value] = { ...bookForm.value };
  resetForm();
}

// Delete book
function deleteBook(index) {
  books.value.splice(index, 1);
}
</script>

<style scoped>
.crud-container {
  max-width: 700px;
  margin: auto;
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

form {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

input {
  padding: 8px;
  margin: 5px;
  flex: 1;
  min-width: 150px;
}

button {
  padding: 8px 12px;
  margin: 5px;
  cursor: pointer;
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 5px;
}

button:hover {
  background: #45a049;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th,
td {
  padding: 10px;
  border: 1px solid #ddd;
  text-align: center;
}

th {
  background: #f4f4f4;
}

td button {
  margin: 0 2px;
  padding: 5px 10px;
  font-size: 14px;
}

td button:first-child {
  background: #2196f3;
}

td button:first-child:hover {
  background: #0b7dda;
}

td button:last-child {
  background: #f44336;
}

td button:last-child:hover {
  background: #da190b;
}
</style>
