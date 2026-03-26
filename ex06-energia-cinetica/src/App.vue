<script setup>
import { ref } from 'vue'

const massa = ref('')
const velocidade = ref('')
const ec = ref(null)

function calcular() {
  const m = Number(massa.value)
  const v = Number(velocidade.value)
  if (Number.isNaN(m) || Number.isNaN(v)) {
    ec.value = null
    return
  }
  ec.value = (m * Math.pow(v, 2)) / 2
}
</script>

<template>
  <div class="app">
    <h1>Energia cinética (Ec = m·v² / 2)</h1>
    <label>Massa (m) <input v-model="massa" type="number" step="any" /></label>
    <label>Velocidade (v) <input v-model="velocidade" type="number" step="any" /></label>
    <button type="button" @click="calcular">Calcular Energia</button>
    <p v-if="ec !== null" class="out">Ec = {{ ec.toFixed(2) }}</p>
  </div>
</template>

<style scoped>
.app {
  max-width: 360px;
  margin: 1rem auto;
  font-family: system-ui, sans-serif;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
label {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}
.out {
  font-size: 1.35rem;
  font-weight: 700;
  margin: 0;
  padding: 0.75rem;
  background: #f5f5f5;
  border-radius: 8px;
  text-align: center;
}
</style>
