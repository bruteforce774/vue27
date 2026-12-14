<script setup>
const newTask = defineModel({
  type: String,
  required: true,
})

defineProps({
  limitReached: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['add'])
</script>

<template>
  <form @submit.prevent="emit('add')">
    <input v-model.trim="newTask" type="text" placeholder="Enter a task name" />

    <button type="submit" :disabled="newTask === '' || limitReached">Add task</button>

    <button type="button" :disabled="newTask === ''" @click="newTask = ''">Clear input</button>
  </form>

  <p>Current input: {{ newTask }}</p>
</template>
