<script setup lang="ts">
import { ref, defineProps, defineEmits, watch } from "vue";

const props = defineProps({
  id: {
    type: String,
    required: true,
  },
  label: {
    type: String,
    required: true,
  },
  type: {
    type: String,
    default: "text", 
  },
  placeholder: {
    type: String,
    default: "Enter the value",
  },
  value: {
    type: String,
    default: "",
  },
  error: {
    type: String,
    default: "",
  },
  inputClass: {
    type: String,
    default: "",
  },
});

const inputValue = ref<string>(props.value);

const emit = defineEmits(["update:value"]);


watch(
  () => props.value,
  (newValue) => {
    console.log("Prop value changed:", newValue);
    inputValue.value = newValue;
  }
);

const errorClass = props.error ? "border-red-500" : "border-gray-300";
</script>

<template>
  <div class="mb-4">
    <label :for="id" class="block text-sm font-medium text-gray-700">{{
      label
    }}</label>

    <input
      v-model="inputValue"
      :id="id"
      :type="type"
      :placeholder="placeholder"
      :class="[
        'mt-1 p-2 block w-full border rounded-md',
        inputClass,
        errorClass,
      ]"
    />

    <p v-if="error" class="text-sm text-red-500">{{ error }}</p>
  </div>
</template>
<style scoped>
input {
  font-size: 1rem;
  line-height: 1.5;
}

input:focus {
  border-color: #3182ce;
  outline: none;
}

label {
  font-weight: bold;
  color: #4a5568;
}
</style>
