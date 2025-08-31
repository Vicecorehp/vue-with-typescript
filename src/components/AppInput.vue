<template>
  <input
      :type="type"
      :placeholder="placeholder"
      :value="value"
      @change="handleChange"
  >
</template>

<script setup lang="ts">
defineProps(['type', 'placeholder', 'value']);
const emits = defineEmits(['input-change']);

function handleChange(event: Event) {
  const target = event.target as HTMLInputElement;
  emits('input-change', target.value || '')
}
</script>

<style scoped>

</style>