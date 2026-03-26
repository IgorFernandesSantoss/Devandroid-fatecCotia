<script setup>
import { ref } from 'vue'

const distancia = ref('')
const tempo = ref('')
const historico = ref([])

function calcular() {
  const d = Number(distancia.value)
  const t = Number(tempo.value)
  if (Number.isNaN(d) || Number.isNaN(t) || t <= 0) return
  historico.value.push({ d, t, v: d / t })
}
</script>

<template>
  <div class="app">
    <h1>Velocidade média (v = d / t)</h1>
    <label>Distância <input v-model="distancia" type="number" step="any" /></label>
    <label>Tempo <input v-model="tempo" type="number" step="any" /></label>
    <button type="button" @click="calcular">Calcular</button>
    <ul>
      <li v-for="(item, i) in historico" :key="i">d={{ item.d }}, t={{ item.t }} → v={{ item.v }}</li>
    </ul>
  </div>
</template>

<style scoped>
.app {
  max-width: 360px;
  margin: 1rem auto;
  font-family: system-ui, sans-serif;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
label {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}
ul {
  margin: 0;
  padding-left: 1.25rem;
}
</style>
