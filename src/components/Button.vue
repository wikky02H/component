<script setup lang="ts">
import { defineProps, defineEmits, computed } from 'vue';

const props = defineProps({
  text: {
    type: String,
    default: 'Click Me',
  },
  type: {
    type: String,
    default: 'primary', 
  },
  size: {
    type: String,
    default: 'medium', 
  },
  disabled: {
    type: Boolean,
    default: false,
  },
  loading: {
    type: Boolean,
    default: false,
  },
  icon: {
    type: String,
    default: '', 
  },
});

const emit = defineEmits(['click']);

const isDisabled = computed(() => props.disabled);
const isLoading = computed(() => props.loading);

const buttonClass = computed(() => {
  return [
    'btn',
    `btn-${props.type}`,
    `btn-${props.size}`,
    isDisabled.value || isLoading.value ? 'opacity-50 cursor-not-allowed' : '',
  ];
});

const handleClick = () => {
  if (!isDisabled.value && !isLoading.value) {
    emit('click');
  }
};
</script>

<template>
  <button
    :class="buttonClass"
    :disabled="isDisabled || isLoading"
    @click="handleClick"
    class="flex items-center justify-center"
  >
    <span v-if="isLoading" class="loader"></span>
    <span v-if="icon" :class="`mr-2 ${icon}`"></span>
    <span>{{ text }}</span>
  </button>
</template>

<style scoped>
.btn {
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  outline: none;
}

.btn-primary {
  background-color: #007bff;
  color: white;
  border: 1px solid #007bff;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
  border: 1px solid #6c757d;
}

.btn-danger {
  background-color: #dc3545;
  color: white;
  border: 1px solid #dc3545;
}

.btn-success {
  background-color: #28a745;
  color: white;
  border: 1px solid #28a745;
}

.btn-small {
  padding: 0.25rem 0.5rem;
  font-size: 0.875rem;
}

.btn-medium {
  padding: 0.5rem 1rem;
  font-size: 1rem;
}

.btn-large {
  padding: 0.75rem 1.5rem;
  font-size: 1.25rem;
}

.loader {
  border: 3px solid #f3f3f3;
  border-top: 3px solid #3498db;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>
