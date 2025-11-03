<template>
  <div class="container">
    <div class="toolbar">
      <button @click="filter='all'"   :class="{active:filter==='all'}">Всі</button>
      <button @click="filter='male'"  :class="{active:filter==='male'}">Чоловіки</button>
      <button @click="filter='female'":class="{active:filter==='female'}">Жінки</button>
    </div>

    <p v-if="filteredUsers.length===0" class="empty">Список юзерів пустий</p>

    <div class="grid">
      <UserCard v-for="u in filteredUsers" :key="u.id" :user="u" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import UserCard from './UserCard.vue'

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

const filter = ref<'all'|'male'|'female'>('all')

const users = ref<User[]>([
  { id:1, firstName:'Олег', lastName:'Коваль', gender:'male', age:25, position:'Розробник',
    photo:'https://randomuser.me/api/portraits/men/1.jpg', hobbies:['Футбол','Код'] },
  { id:2, firstName:'Марія', lastName:'Шевченко', gender:'female', age:17, position:'Дизайнер',
    photo:'https://randomuser.me/api/portraits/women/2.jpg', hobbies:['Малювання','Йога'] },
  { id:3, firstName:'Іван', lastName:'Петренко', gender:'male', age:30, position:'Менеджер',
    photo:'https://randomuser.me/api/portraits/men/3.jpg', hobbies:['Подорожі','Кіно'] },
  { id:4, firstName:'Анна', lastName:'Бондар', gender:'female', age:22, position:'Тестувальник',
    photo:'https://randomuser.me/api/portraits/women/4.jpg', hobbies:['Танці','Кулінарія'] },
  { id:5, firstName:'Петро', lastName:'Лисенко', gender:'male', age:19, position:'Студент',
    photo:'https://randomuser.me/api/portraits/men/5.jpg', hobbies:['Ігри','Програмування'] },
  { id:6, firstName:'Софія', lastName:'Мельник', gender:'female', age:28, position:'HR',
    photo:'https://randomuser.me/api/portraits/women/6.jpg', hobbies:['Читання','Фітнес'] },
  { id:7, firstName:'Дмитро', lastName:'Ткач', gender:'male', age:35, position:'Архітектор',
    photo:'https://randomuser.me/api/portraits/men/7.jpg', hobbies:['Рибалка','Авто'] },
  { id:8, firstName:'Олена', lastName:'Кравець', gender:'female', age:16, position:'Школярка',
    photo:'https://randomuser.me/api/portraits/women/8.jpg', hobbies:['Музика','Танці'] },
  { id:9, firstName:'Василь', lastName:'Сидоренко', gender:'male', age:40, position:'Директор',
    photo:'https://randomuser.me/api/portraits/men/9.jpg', hobbies:['Гольф','Вино'] },
  { id:10, firstName:'Юлія', lastName:'Захарчук', gender:'female', age:27, position:'Маркетолог',
    photo:'https://randomuser.me/api/portraits/women/10.jpg', hobbies:['Фотографія','Подорожі'] },
])

const filteredUsers = computed(() => {
  if (filter.value === 'all') return users.value
  return users.value.filter(u => u.gender === filter.value)
})
</script>

<style scoped>
.container { padding:20px; max-width:1200px; margin:0 auto; }
.toolbar { text-align:center; margin-bottom:20px; }
.toolbar button {
  margin:0 8px; padding:10px 20px; border:none; border-radius:8px;
  background:#f0f0f0; cursor:pointer; transition:.2s;
}
.toolbar button.active { background:#1976d2; color:#fff; }
.toolbar button:hover { background:#e3f2fd; }
.grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(280px,1fr)); gap:20px; }
.empty { text-align:center; color:#888; font-style:italic; margin:40px 0; }
</style>