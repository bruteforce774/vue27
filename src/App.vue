<script setup>
import { ref } from 'vue'
const appName = 'Task Manager'
const description = 'Organize your tasks and stay productive.'
const author = 'Daniel'
const taskCount = ref(5)

function addTask() {
  taskCount.value++
}
</script>

<template>
  <h1>{{ appName }}</h1>
  <p>{{ description }}</p>
  <p>Created by: {{ author }}</p>
  <p>You have {{ taskCount }} tasks.</p>
  <button @click="addTask">Add task</button>
</template>

<style scoped>
h1 {
  color: #42b883;
}
</style>
