<template>
  <div class="user-card" :class="{ adult: user.age > 18 }">
    <img :src="user.photo" alt="photo" class="photo" />
    <h3>{{ user.firstName }} {{ user.lastName }}</h3>
    <p><strong>Стать:</strong> {{ user.gender === 'male' ? 'Чоловік' : 'Жінка' }}</p>
    <p v-if="user.age > 18"><strong>Вік:</strong> {{ user.age }}</p>
    <p v-else><strong>Вік:</strong> <em>Менше 18</em></p>
    <p><strong>Посада:</strong> {{ user.position }}</p>

    <div class="hobbies">
      <strong>Хобі:</strong>
      <ul>
        <li v-for="(hobby, i) in user.hobbies" :key="i">{{ hobby }}</li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
import { defineProps } from 'vue'

interface User {
  id: number
  firstName: string
  lastName: string
  gender: 'male' | 'female'
  age: number
  position: string
  photo: string
  hobbies: string[]
}

defineProps<{ user: User }>()
</script>

<style scoped>
.user-card {
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 16px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,.1);
  background: #fff;
  transition: transform .2s;
}
.user-card:hover { transform: translateY(-5px); }
.photo { width: 80px; height: 80px; border-radius: 50%; object-fit: cover; margin-bottom: 12px; }
.adult { background:#e3f2fd; border-color:#2196f3; }
.hobbies ul { padding:0; list-style:none; }
.hobbies li { display:inline-block; background:#f0f0f0; margin:3px; padding:4px 8px; border-radius:12px; font-size:.9em; }
</style>