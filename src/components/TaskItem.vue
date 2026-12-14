<script setup>
defineProps({
  task: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['toggle', 'remove'])
</script>

<template>
  <li>
    <label>
      <input type="checkbox" :checked="task.completed" @change="emit('toggle', task.id)" />

      <span :class="{ completed: task.completed }">
        {{ task.title }}
      </span>
    </label>

    <button type="button" @click="emit('remove', task.id)">Remove</button>
  </li>
</template>

<style scoped>
.completed {
  text-decoration: line-through;
  opacity: 0.6;
}
</style>
