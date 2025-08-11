<script setup lang="ts">
import { defineProps, defineEmits } from 'vue';

interface Option {
  label: string;
  value: string | number;
}

const props = defineProps({
  options: {
    type: Array as () => Option[],
    required: true,
  },
  selectedValues: {
    type: Array as () => (string | number)[],
    default: () => [],
  },
});

const emit = defineEmits<{
  (event: 'update:selectedValues', selectedValues: (string | number)[]): void;
}>();

const selectedValues = props.selectedValues;
</script>
<template>
  <div class="space-y-2">
    <div v-for="(option, index) in options" :key="index" class="flex items-center">
      <input
        type="checkbox"
        :id="String(option.value)"  
        :value="option.value"
        v-model="selectedValues"
        class="mr-2"
      />
      <label :for="String(option.value)" class="text-gray-700">{{ option.label }}</label> 
    </div>
  </div>
</template>




