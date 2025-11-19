<script setup lang="ts">
import { defineProps, defineEmits, ref } from 'vue'
import BaseButton from './BaseButton.vue'

const props = defineProps<{ count: number; doubleCount: number }>()
const emit = defineEmits<{
  (e: 'increment'): void
  (e: 'set', value: number): void
}>()

const inputVal = ref(props.count)

function onInc() {
  emit('increment')
}

function onSet() {
  const n = Number(inputVal.value)
  if (!Number.isNaN(n)) emit('set', n)
}
</script>

<template>
  <div class="child">
    <h3>Componente hijo</h3>
    <p><strong>Cuenta (prop):</strong> {{ props.count }}</p>
    <p><strong>Doble (prop):</strong> {{ props.doubleCount }}</p>

    <div style="margin-top: 0.5rem">
      <BaseButton @click="onInc">Incrementar desde hijo</BaseButton>
      <label style="margin-left: 1rem">
        Fijar cuenta:
        <input type="number" v-model.number="inputVal" @keyup.enter="onSet" />
        <button @click="onSet" style="margin-left: 0.4rem">Fijar</button>
      </label>
    </div>
  </div>
</template>

<style scoped>
.child {
  border: 1px dashed #ccc;
  padding: 0.6rem;
  margin-top: 0.8rem;
  border-radius: 6px;
}
button {
  padding: 0.3rem 0.6rem;
}
input {
  margin-left: 0.4rem;
  width: 6rem;
}
</style>
