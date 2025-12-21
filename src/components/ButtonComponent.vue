<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  hideObject: boolean
  label: string
}>()

const buttonClass = computed(() => (props.hideObject ? 'pressed' : ''))

const emits = defineEmits(['handleButtonClick'])
</script>

<template>
  <button @click="emits('handleButtonClick')" :class="buttonClass">{{ label }}</button>
</template>

<style>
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
