<template>
  <div class="counter-card">
    <h2>Contador con Vue.js</h2>
    <p class="count">{{ count }}</p>
    <div class="buttons">
      <button @click="decrementar" class="btn btn-minus">-</button>
      <button @click="incrementar" class="btn btn-plus">+</button>
    </div>
    <button @click="reiniciar" class="btn btn-reset">Reiniciar</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

function incrementar() {
  count.value++
}

function decrementar() {
  if (count.value > 0) count.value--
}

function reiniciar() {
  count.value = 0
}
</script>

<style scoped>
.counter-card {
  font-family: 'Segoe UI', sans-serif;
  max-width: 320px;
  margin: 40px auto;
  padding: 24px;
  border-radius: 12px;
  background: #ffffff;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  text-align: center;
}
.count {
  font-size: 48px;
  font-weight: bold;
  color: #41B883;
  margin: 12px 0;
}
.buttons { display: flex; gap: 12px; justify-content: center; margin-bottom: 12px; }
.btn {
  border: none;
  padding: 10px 18px;
  border-radius: 8px;
  font-size: 18px;
  cursor: pointer;
  color: white;
}
.btn-plus { background: #41B883; }
.btn-minus { background: #e74c3c; }
.btn-reset { background: #34495e; width: 100%; }
</style>
