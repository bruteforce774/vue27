<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ResetTasksButton from './components/ResetTasksButton.vue'

const appName = 'Task Manager'
const description = 'Organize your tasks and stay productive.'
const author = 'Daniel'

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

let nextId = 3

function addTask() {
  if (newTask.value === '') return
  if (tasks.value.length >= 10) return

  tasks.value.push({
    id: nextId++,
    title: newTask.value,
    completed: false,
  })

  newTask.value = ''
}

function removeTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function resetTasks() {
  tasks.value = []
}

function clearInput() {
  newTask.value = ''
}
</script>

<template>
  <AppHeader :app-name="appName" :description="description" :author="author" />

  <p>You have {{ tasks.length }} tasks.</p>

  <form @submit.prevent="addTask">
    <input v-model.trim="newTask" type="text" placeholder="Enter a task name" />

    <button type="submit" :disabled="newTask === '' || tasks.length >= 10">Add task</button>

    <button type="button" :disabled="newTask === ''" @click="clearInput">Clear input</button>
  </form>

  <p>Current input: {{ newTask }}</p>

  <ResetTasksButton :disabled="tasks.length === 0" @reset="resetTasks" />

  <h2>My tasks</h2>

  <p v-if="tasks.length === 0">No tasks yet. Add a task to get started!</p>

  <ul v-else>
    <li v-for="task in tasks" :key="task.id">
      <label>
        <input type="checkbox" v-model="task.completed" />

        <span :class="{ completed: task.completed }">
          {{ task.title }}
        </span>
      </label>

      <button type="button" @click="removeTask(task.id)">Remove</button>
    </li>
  </ul>
</template>

<style scoped>
.completed {
  text-decoration: line-through;
  opacity: 0.6;
}
</style>
