<script setup>
import { ref } from 'vue'
const appName = 'Task Manager'
const description = 'Organize your tasks and stay productive.'
const author = 'Daniel'

const taskCount = ref(5)
const newTask = ref('')

function addTask() {
  if (taskCount.value < 10) taskCount.value++
}

function removeTask() {
  if (taskCount.value > 0) taskCount.value--
}

function resetTasks() {
  taskCount.value = 0
}

function clearInput() {
  newTask.value = ''
}
</script>

<template>
  <h1>{{ appName }}</h1>
  <p>{{ description }}</p>
  <p>Created by: {{ author }}</p>
  <p>You have {{ taskCount }} tasks.</p>
  <input v-model.trim="newTask" type="text" placeholder="Enter a task name" />
  <p>Current input: {{ newTask }}</p>
  <p>Character count: {{ newTask.length }}</p>
  <button :disabled="taskcount >= 10" @click="addTask">Add task</button>
  <button :disabled="taskCount === 0" @click="removeTask">Remove task</button>
  <button :disabled="taskCount === 0" @click="resetTasks">Reset tasks</button>
  <button :disabled="newTask === ''" @click="clearInput">Clear input</button>
</template>

<style scoped>
h1 {
  color: #42b883;
}
</style>
