<script setup>
const appName = 'Task Manager'
const description = 'Organize your tasks and stay productive.'
const author = 'Daniel'
</script>

<template>
  <header>
    <h1>{{ appName }}</h1>
    <p>{{ description }}</p>
    <p>Created by: {{ author }}</p>
  </header>
</template>

<style scoped>
h1 {
  color: #42b883;
}
</style>
