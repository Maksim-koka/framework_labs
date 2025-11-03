<template>
  <div class="app">
    <h1>Лабораторна робота №5</h1>
    <UserList />
  </div>
</template>

<script setup lang="ts">
import UserList from './components/UserList.vue'
</script>

<style>
.app { font-family:'Segoe UI',sans-serif; }
h1 { text-align:center; color:#1976d2; margin-bottom:30px; }
</style>