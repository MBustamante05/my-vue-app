<script setup lang="ts">

import { useCounterStore } from './stores/counter'
import CounterDisplay from './components/CounterDisplay.vue'

const counter = useCounterStore()
</script>

<template>
  <div style="font-family: system-ui, sans-serif; padding: 1rem">
    <h1>Contador con Pinia</h1>

    <p>
      Cuenta: <strong>{{ counter.count }}</strong>
    </p>
    <p>
      Doble: <strong>{{ counter.doubleCount }}</strong>
    </p>

    <div style="display: flex; gap: 0.5rem; margin-top: 0.5rem">
      <button @click="counter.increment">Incrementar</button>
      <button @click="counter.count = 0">Reiniciar</button>
    </div>

    <div style="margin-top: 0.75rem">
      <label
        >Establecer valor:
        <input type="number" v-model.number="counter.count" />
      </label>
    </div>

    <hr />

    <CounterDisplay :count="counter.count" @increase="counter.increment" />
  </div>
</template>

<style scoped></style>
