<script setup lang="ts">
import { defineProps } from 'vue';

const props = defineProps<{
  componentName: string | null;
}>();
console.log("props =>",props.componentName)
</script>

<template>
  <header class="bg-gray-800 text-white p-4">
    <h1 class="text-lg">{{ componentName ? componentName : 'Select a Component' }}</h1>
  </header>
</template>



