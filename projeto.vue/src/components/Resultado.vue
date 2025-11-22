<template>
  <div>
    <h3>Resultado: {{ resultado }}</h3>
  </div>
</template>

<script setup>
defineProps(['resultado'])
</script>

<style scoped>
h3 {
  margin-top: 20px;
  font-weight: bold;
}
</style>
