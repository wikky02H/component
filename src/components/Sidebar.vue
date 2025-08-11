<script setup lang="ts">
import { defineEmits } from "vue";
import { components } from "../constants/appData";

const emit = defineEmits<{
  (event: "componentClicked", componentName: string): void;
}>();

const handleClick = (componentName: string) => {
  emit("componentClicked", componentName);
};
</script>
<template>
  <aside class="bg-gray-700 text-white w-64 min-h-screen p-4">
    <ul>
      <li class="py-2" v-for="component in components" :key="component.name">
        <a href="#" @click.prevent="handleClick(component.name)">
          {{ component.name }}
        </a>
      </li>
    </ul>
  </aside>
</template>
