<template>
  <div class="calculadora">
    <h1>Calculadora Aritmética</h1>

    <NumeroInput :modelValue="dados.numero1" @update:modelValue="val => dados.numero1 = val" placeholder="Número 1" />
    <NumeroInput :modelValue="dados.numero2" @update:modelValue="val => dados.numero2 = val" placeholder="Número 2" />

    <OperacaoSelect :modelValue="dados.operacao" @update:modelValue="val => dados.operacao = val" />

    <Resultado :resultado="resultado" />
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue'
import NumeroInput from './components/NumeroInput.vue'
import OperacaoSelect from './components/OperacaoSelect.vue'
import Resultado from './components/Resultado.vue'

const dados = reactive({
  numero1: 0,
  numero2: 0,
  operacao: '+'
})

const resultado = computed(() => {
  switch (dados.operacao) {
    case '+': return dados.numero1 + dados.numero2
    case '-': return dados.numero1 - dados.numero2
    case '*': return dados.numero1 * dados.numero2
    case '/': return dados.numero2 !== 0 ? (dados.numero1 / dados.numero2).toFixed(2) : 'Erro: divisão por zero'
    default: return 0
  }
})
</script>

<style scoped>
.calculadora {
  max-width: 400px;
  margin: 2rem auto;
  padding: 1rem;
  border-radius: 8px;
  box-shadow: 0 0 10px #ccc;
  text-align: center;
  font-family: Arial, sans-serif;
}
</style>
