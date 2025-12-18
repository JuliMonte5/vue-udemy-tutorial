<script setup lang="ts">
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

let hideObject = false

const handleClick = () => {
  hideObject = !hideObject
}

const obj = {
  fruit: 'Banana',
  price: 3.0,
  description: 'a banana',
}
</script>

<template>
  <button :class="hideObject ? 'pressed' : ''" @click="handleClick">Hide Object Iteration</button>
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

button {
  width: fit-content;
  height: fit-content;
  justify-self: center;
  align-self: center;
  padding: 1rem;
  border: 1px solid;
  border-radius: 5px;
  background-color: #fca311;
  font-weight: 400;
}

button:hover {
  cursor: pointer;
  color: #fff;
}

button.pressed {
  color: #fff;
}
</style>
