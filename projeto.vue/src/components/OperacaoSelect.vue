<template>
  <select :value="modelValue" @change="$emit('update:modelValue', $event.target.value)">
    <option value="+">Somar (+)</option>
    <option value="-">Subtrair (-)</option>
    <option value="*">Multiplicar (×)</option>
    <option value="/">Dividir (÷)</option>
  </select>
</template>

<script setup>
defineProps(['modelValue'])
</script>

<style scoped>
select {
  margin: 10px;
  padding: 8px;
  font-size: 16px;
}
</style>
