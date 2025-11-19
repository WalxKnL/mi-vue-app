<script setup lang="ts">
import { defineProps } from 'vue'

const props = defineProps<{ type?: 'button' | 'submit' | 'reset'; disabled?: boolean }>()
</script>

<template>
  <button :type="props.type ?? 'button'" :disabled="props.disabled" class="base-btn">
    <slot />
  </button>
</template>

<style scoped>
.base-btn {
  background: #0069ed;
  color: white;
  border: none;
  padding: 0.4rem 0.8rem;
  border-radius: 4px;
  cursor: pointer;
}
.base-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
