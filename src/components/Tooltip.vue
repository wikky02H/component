<script setup lang="ts">
import { defineProps, ref } from "vue";

const props = defineProps({
  content: {
    type: String,
    required: true,
  },
});

const visible = ref(false);

const showTooltip = () => {
  visible.value = true;
};

const hideTooltip = () => {
  visible.value = false;
};
</script>
<template>
  <div
    class="relative inline-block"
    @mouseenter="showTooltip"
    @mouseleave="hideTooltip"
  >
    <slot></slot>

    <div
      v-if="visible"
      class="absolute bottom-full mb-2 left-1/2 transform -translate-x-1/2 w-max px-2 py-1 text-sm text-white bg-black rounded-md shadow-lg transition-opacity duration-300"
    >
      {{ content }}
    </div>
  </div>
</template>
