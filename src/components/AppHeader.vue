<script setup>
defineProps({
  appName: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  author: {
    type: String,
    required: true,
  },
})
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
