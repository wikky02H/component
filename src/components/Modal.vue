<script setup lang="ts">
import { defineProps, defineEmits } from "vue";

const props = defineProps({
  title: String,
  content: String,
  isVisible: Boolean,
  actions: {
    type: Array as () => Array<{
      text: string;
      type?: "primary" | "secondary";
      action?: () => void;
    }>,
    default: () => [],
  },
});

const emit = defineEmits<{
  (event: "close"): void;
}>();

const close = () => {
  emit("close");
};
</script>
<template>
  <div
    v-if="isVisible"
    class="fixed inset-0 bg-gray-800 bg-opacity-50 z-50 flex items-center justify-center"
  >
    <div class="bg-white rounded-lg w-96 p-6">
      <div class="flex justify-between items-center">
        <h3 class="text-lg font-semibold text-gray-800">{{ title }}</h3>
        <button @click="close" class="text-gray-500 hover:text-gray-700">
          <span class="material-icons">close</span>
        </button>
      </div>

      <div class="mt-4">
        <p class="text-gray-600">{{ content }}</p>
      </div>

      <div class="mt-6 flex justify-end space-x-2">
        <button
          v-for="(btn, index) in props.actions"
          :key="index"
          @click="btn.action"
          :class="[
            'px-4 py-2 rounded-md',
            btn.type === 'primary'
              ? 'bg-blue-600 text-white hover:bg-blue-700'
              : 'bg-gray-300 text-gray-700 hover:bg-gray-400',
          ]"
        >
          {{ btn.text }}
        </button>
      </div>
    </div>
  </div>
</template>
<style scoped>
.fixed {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
}
.bg-white {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.material-icons {
  font-family: "Material Icons";
  font-size: 20px;
}
</style>
