<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import AppPanel from './components/AppPanel.vue'
import ResetTasksButton from './components/ResetTasksButton.vue'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'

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

function toggleTask(id) {
  const task = tasks.value.find((task) => task.id === id)

  if (task) {
    task.completed = !task.completed
  }
}

function removeTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function resetTasks() {
  tasks.value = []
}
</script>

<template>
  <AppHeader :app-name="appName" :description="description" :author="author" />

  <AppPanel>
    <template #header>
      <h2>Add a task</h2>
    </template>

    <TaskForm v-model="newTask" :limit-reached="tasks.length >= 10" @add="addTask" />

    <template #footer>
      <small>You can have a maximum of 10 tasks.</small>
    </template>
  </AppPanel>

  <AppPanel>
    <template #header>
      <p>You have {{ tasks.length }} tasks.</p>
    </template>

    <TaskList :tasks="tasks" @toggle="toggleTask" @remove="removeTask" />

    <template #footer>
      <ResetTasksButton :disabled="tasks.length === 0" @reset="resetTasks" />
    </template>
  </AppPanel>
</template>
