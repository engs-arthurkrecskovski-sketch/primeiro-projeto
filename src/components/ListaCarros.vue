<script setup>
import { ref } from 'vue' // Ajustado o import aqui

const carroNovo = ref('')


const carros = ref([
  'Gol', 'Uno', 'Palio', 'Celta', 'Corsa', 'Fiesta', 'Ka', 'Onix', 'HB20', 'Sandero'
])

function adicionar(){
    
    if (carroNovo.value.trim() !== '') { 
        carros.value.push(carroNovo.value)
        carroNovo.value = ''
    }
}
</script>

<template>
<section>
  <h2>Lista de carros</h2>

  <input type="text" v-model="carroNovo">
  <button @click="adicionar">Adicionar</button>

  <ul>
      <li v-for="carro in carros" :key="carro">{{ carro }}</li>
  </ul>
</section>
</template>