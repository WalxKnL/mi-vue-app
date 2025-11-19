<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCounterStore } from './stores/counter'
import CounterChild from './components/CounterChild.vue'
import BaseButton from './components/BaseButton.vue'

const counter = useCounterStore()
const { count, doubleCount } = storeToRefs(counter)

function increment() {
  counter.increment()
}

function setCount(val: number) {
  counter.setCount(val)
}
</script>

<template>
  <div class="app">
    <h1>Ejemplo: Pinia + Vue 3</h1>

    <p><strong>Cuenta:</strong> {{ count }}</p>
    <p><strong>Doble (computed):</strong> {{ doubleCount }}</p>

    <div>
      <BaseButton @click="increment">Incrementar</BaseButton>
      <label style="margin-left: 1rem">
        Modificar cuenta:
        <input type="number" v-model.number="count" />
      </label>
    </div>

    <hr />

    <p>Explicación rápida:</p>
    <ul>
      <li><code>count</code> es un ref reactivo proveniente de la store.</li>
      <li><code>doubleCount</code> es un computed basado en <code>count</code>.</li>
      <li>El botón llama a <code>increment()</code> que actualiza la store.</li>
      <li>
        El <code>input</code> usa <code>v-model.number</code> para editar
        <code>count</code> directamente.
      </li>
    </ul>

    <CounterChild
      :count="count"
      :doubleCount="doubleCount"
      @increment="increment"
      @set="setCount"
    />
  </div>
</template>

<style scoped>
.app {
  font-family: system-ui, sans-serif;
  padding: 1rem;
}
button {
  padding: 0.4rem 0.8rem;
}
input {
  margin-left: 0.5rem;
  width: 6rem;
}
</style>
