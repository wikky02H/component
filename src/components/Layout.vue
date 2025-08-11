<script setup lang="ts">
import { defineEmits } from 'vue';
import Header from './Header.vue';
import Sidebar from './Sidebar.vue';
import { defineProps } from 'vue';

const emit = defineEmits<{
  (event: 'componentClicked', componentName: string): void;
}>();

const loadComponent = (componentName: string) => {
  emit('componentClicked', componentName); 
};
const props = defineProps<{
  componentName: string | null;
}>();
</script>

<template>
  <div class="flex">
    <Sidebar @componentClicked="loadComponent" />
    <div class="flex-1">
      <Header :componentName="componentName" />
      <main class="p-6">
        <slot></slot>
      </main>
    </div>
  </div>
</template>
