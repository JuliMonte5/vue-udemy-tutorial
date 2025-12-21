<script setup lang="ts">
import { ref } from 'vue'
import ButtonComponent from './components/ButtonComponent.vue'
import CountComponent from './components/CountComponent.vue'
import { useMainStore } from './store/mainStore'

const objArr = [
  {
    fruit: 'Apple',
    price: 1.0,
    description: 'an apple',
  },
  {
    fruit: 'Pear',
    price: 2.0,
    description: 'a pear',
  },
  {
    fruit: 'Banana',
    price: 3.0,
    description: 'a banana',
  },
]

const hideObject = ref(false)

const handleClick = () => (hideObject.value = !hideObject.value)

const handleIncrement = useMainStore().increment

const obj = {
  fruit: 'Banana',
  price: 3.0,
  description: 'a banana',
}
</script>

<template>
  <ButtonComponent
    @handleButtonClick="handleClick"
    :hideObject="hideObject"
    label="Hide Object Iteration"
  />
  <ButtonComponent
    @handleButtonClick="handleIncrement"
    :hideObject="hideObject"
    label="Increment Counter"
  />
  <div class="uls">
    <h2>Test for object array</h2>
    <ul>
      <li :key="fruit" v-for="{ fruit, price, description } in objArr">
        Fruta: {{ fruit }} Precio: {{ price }} Descripción: {{ description }}
      </li>
    </ul>
    <h2>Test for object</h2>
    <ul v-if="!hideObject">
      <li :key="value" v-for="(value, key) in obj">{{ key }} : {{ value }}</li>
    </ul>
    <h2>Test for array (conditional render)</h2>
    <ul>
      <!-- template sería el análogo a un React Fragment aca -->
      <template :key="fruit" v-for="{ fruit, price, description } in objArr">
        <li v-if="fruit !== 'Banana'">
          Fruta: {{ fruit }} Precio: {{ price }} Descripción: {{ description }}
        </li>
      </template>
    </ul>
    <CountComponent />
  </div>
</template>

<style>
h1 {
  color: black;
}

.uls {
  display: flex;
  flex-direction: column;
}
</style>
