<script setup>
const appName = 'Task Manager'
const description = 'Organize your tasks and stay productive.'
const author = 'Daniel'
const taskCount = 5
</script>

<template>
  <h1>{{ appName }}</h1>
  <p>{{ description }}</p>
  <p>Created by: {{ author }}</p>
  <p>You have {{ taskCount }} tasks.</p>
</template>

<style scoped>
h1 {
  color: #42b883;
}
</style>
