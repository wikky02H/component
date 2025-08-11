<script setup lang="ts">
import { ref, defineProps, defineEmits } from "vue";

interface Option {
  label: string;
  value: string | number;
}

const props = defineProps({
  options: {
    type: Array as () => Option[],
    required: true,
    validator(value: Option[]) {
      return value.every((option) => "label" in option && "value" in option);
    },
  },
  placeholder: {
    type: String,
    default: "Select an option",
  },
  selectedValue: {
    type: String,
    default: "",
  },
});

const emit = defineEmits(["update:selectedValue"]);

const isOpen = ref(false);
const selectedLabel = ref(props.selectedValue);

const toggleDropdown = () => {
  isOpen.value = !isOpen.value;
};

const selectOption = (option: Option) => {
  selectedLabel.value = option.label;
  emit("update:selectedValue", option.value);
  isOpen.value = false;
};
</script>
<template>
  <div class="relative inline-block text-left">
    <button
      type="button"
      class="inline-flex justify-between w-full rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 focus:ring-offset-gray-100"
      @click="toggleDropdown"
    >
      {{ selectedLabel || placeholder }}
      <svg
        class="ml-2 h-5 w-5 text-gray-400"
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 20 20"
        stroke="currentColor"
        aria-hidden="true"
      >
        <path
          fill-rule="evenodd"
          d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z"
          clip-rule="evenodd"
        />
      </svg>
    </button>

    <div
      v-if="isOpen"
      class="absolute right-0 z-10 mt-2 w-56 rounded-md shadow-lg bg-white ring-1 ring-black ring-opacity-5 focus:outline-none"
    >
      <div class="py-1" role="none">
        <a
          v-for="option in options"
          :key="option.value"
          href="#"
          @click.prevent="selectOption(option)"
          class="text-gray-700 block px-4 py-2 text-sm"
        >
          {{ option.label }}
        </a>
      </div>
    </div>
  </div>
</template>

<style scoped>
.relative {
  position: relative;
}
.absolute {
  position: absolute;
}
</style>
