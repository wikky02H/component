<script setup lang="ts">
import { defineProps } from "vue";

interface Action {
  text: string;
  action: (event: MouseEvent) => void;
  type: "primary" | "secondary";
}

const props = defineProps({
  title: {
    type: String,
    required: true,
  },
  content: {
    type: String,
    required: true,
  },
  image: {
    type: String,
    default: "",
  },
  actions: {
    type: Array as () => Action[],
    default: () => [],
  },
});
</script>

<template>
  <div class="max-w-sm rounded-lg border shadow-lg bg-white">
    <div
      v-if="image"
      class="h-48 w-full bg-cover rounded-t-lg"
      :style="{ backgroundImage: 'url(' + image + ')' }"
    ></div>

    <div class="p-4">
      <h2 class="text-xl font-semibold text-gray-800">{{ title }}</h2>

      <p class="mt-2 text-gray-600">{{ content }}</p>

      <div v-if="actions.length > 0" class="mt-4 space-x-2">
        <button
          v-for="(action, index) in actions"
          :key="index"
          :class="[
            'px-4 py-2 rounded-md text-white',
            action.type === 'primary' ? 'bg-blue-600' : 'bg-gray-400',
          ]"
          @click="action.action"
        >
          {{ action.text }}
        </button>
      </div>
    </div>
  </div>
</template>
<style scoped>
div {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

div:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}
</style>
