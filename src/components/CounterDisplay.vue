<script setup lang="ts">

import { defineProps, defineEmits } from 'vue'

const props = defineProps<{ count: number }>()
const emit = defineEmits<{
  (e: 'increase'): void
}>()

function onIncrease() {
  emit('increase')
}
</script>

<template>
  <div
    class="counter-display"
    style="border: 1px solid #ddd; padding: 0.75rem; border-radius: 6px; display: inline-block"
  >
    <strong>Componente hijo:</strong>
    <div>Valor (prop): {{ props.count }}</div>
    <button @click="onIncrease" style="margin-top: 0.5rem">Aumentar (desde hijo)</button>
  </div>
</template>

<style scoped>
button {
  cursor: pointer;
}
</style>
