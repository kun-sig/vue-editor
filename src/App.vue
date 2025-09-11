<script setup lang="ts">
import SvgIcon from './components/SvgIcon.vue'
</script>

<template>
  <div style="border: 1px solid #ddd; background-color: aqua">
    <SvgIcon name="bold" :size="24" />
  </div>
  <button style="border: none; background: none">
    <SvgIcon name="bold" :size="24" />
  </button>
</template>
 
<style scoped></style>
