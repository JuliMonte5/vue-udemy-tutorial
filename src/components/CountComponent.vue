<script lang="ts" setup>
import { useMainStore } from '@/store/mainStore'

const mainStore = useMainStore()
</script>

<template>
  <div class="counter">Count: {{ mainStore.count }}</div>
</template>

<style>
.counter {
  color: #fff;
}
</style>
