<script setup>
import { ref } from 'vue'
const appName = 'Task Manager'
const description = 'Organize your tasks and stay productive.'
const author = 'Daniel'

const taskCount = ref(5)
const newTask = ref('')

const tasks = ref([
  {
    id: 1,
    title: 'Learn Vue',
    completed: false,
  },
  {
    id: 2,
    title: 'Build a task manager',
    completed: false,
  },
])

function addTask() {
  if (newTask.value === '') return
  if (taskCount.value >= 10) return
  taskCount.value++
  newTask.value = ''
}

function removeTask() {
  if (taskCount.value > 0) taskCount.value--
}

function resetTasks() {
  taskCount.value = 0
}

function completeFirstTask() {
  tasks.value[0].completed = true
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

  <form @submit.prevent="addTask">
    <input v-model.trim="newTask" type="text" placeholder="Enter a task name" />
    <button type="submit" :disabled="newTask === '' || taskCount >= 10">Add tasks</button>
    <button type="button" :disabled="newTask === ''" @click="clearInput">Clear input</button>
  </form>

  <p>Current input: {{ newTask }}</p>

  <button :disabled="taskCount === 0" @click="removeTask">Remove task</button>

  <button :disabled="taskCount === 0" @click="resetTasks">Reset tasks</button>

  <hr />

  <h2>My first task object</h2>
  <p>ID: {{ tasks[0].id }}</p>
  <p>Title: {{ tasks[0].title }}</p>
  <p>Completed: {{ tasks[0].completed }}</p>
  <button @click="completeFirstTask">Complete first task</button>

  <h2>My second task object</h2>
  <p>ID: {{ tasks[1].id }}</p>
  <p>Title: {{ tasks[1].title }}</p>
  <p>Completed: {{ tasks[1].completed }}</p>
</template>

<style scoped>
h1 {
  color: #42b883;
}
</style>
