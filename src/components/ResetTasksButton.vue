<script setup>
defineProps({
  disabled: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['reset'])
</script>

<template>
  <button type="button" :disabled="disabled" @click="emit('reset')">Reset tasks</button>
</template>
