<script setup>
import { computed, ref } from 'vue'

const base = ref('')
const altura = ref('')
const area = computed(() => Number(base.value) * Number(altura.value))
const grande = computed(() => area.value > 100)
</script>

<template>
  <div class="app">
    <h1>Área (a = b · h)</h1>
    <label>Base <input v-model="base" type="number" step="any" /></label>
    <label>Altura <input v-model="altura" type="number" step="any" /></label>
    <p
      class="res"
      :style="{
        borderColor: grande ? '#c62828' : '#1565c0',
        color: grande ? '#c62828' : '#1565c0',
      }"
    >
      Área: {{ area }}
    </p>
    <p v-if="grande" class="msg alerta">Atenção: Área Grande</p>
    <p v-else class="msg padrao">Área dentro do padrão</p>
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
.res {
  border: 2px solid;
  padding: 0.5rem;
  margin: 0;
  font-weight: 600;
}
.msg {
  margin: 0;
  padding: 0.5rem;
  border-radius: 4px;
}
.alerta {
  background: #ffebee;
}
.padrao {
  background: #e3f2fd;
}
</style>
