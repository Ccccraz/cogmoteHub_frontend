<script setup lang="ts">
import DashBoard from './views/DashBoard.vue'
import { useColorMode } from '@vueuse/core'

const mode = useColorMode()
mode.value = 'dark'
</script>

<template>
  <DashBoard />
</template>

<style scoped></style>
