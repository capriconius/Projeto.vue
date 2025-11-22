<template>
  <input
    type="number"
    :value="modelValue"
    @input="$emit('update:modelValue', Number($event.target.value))"
    :placeholder="placeholder"
  />
</template>

<script setup>
defineProps(['modelValue', 'placeholder'])
</script>

<style scoped>
input {
  margin: 10px;
  padding: 8px;
  font-size: 16px;
}
</style>
