<template>
  <div class="app">
    <!-- Header -->
    <header class="header">
      <h1>Skill Tracker</h1>
      <p class="subtitle">Отслеживание прогресса обучения</p>
    </header>

    <!-- Goals list -->
    <main class="content">
      <ul class="goals">
        <li v-for="goal in goals" :key="goal.id" class="goal">
          <div class="goal-title">{{ goal.title }}</div>
          <div class="goal-progress">
            Прогресс: {{ goal.progress }}%
          </div>
        </li>
      </ul>
    </main>


  </div>
</template>


<script setup>
import { ref } from 'vue'
import './style.css'

const goals = ref([
  { id: 1, title: 'Выучить Vue', progress: 20 },
  { id: 2, title: 'Разобраться с Git', progress: 60 }
])
</script>