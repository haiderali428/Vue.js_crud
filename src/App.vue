<template>
  <div id="app">
    <h1>📚 Book Management System</h1>
    <BookCrud />
  </div>
</template>

<script setup>
import BookCrud from "./components/BookCrud.vue";
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f4f4f4;
  margin: 0;
  padding: 0;
}
#app {
  padding: 20px;
  text-align: center;
}
</style>
