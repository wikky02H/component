<script setup lang="ts">
import { ref } from "vue";

const isMenuOpen = ref(false);

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};
</script>
<template>
  <nav class="bg-gray-800 text-white p-4">
    <div class="max-w-7xl mx-auto flex justify-between items-center">
      <a href="/" class="text-xl font-semibold">MyApp</a>

      <div class="hidden md:flex space-x-4">
        <a href="/" class="hover:bg-gray-700 px-3 py-2 rounded-md">Home</a>
        <a href="/about" class="hover:bg-gray-700 px-3 py-2 rounded-md"
          >About</a
        >
        <a href="/services" class="hover:bg-gray-700 px-3 py-2 rounded-md"
          >Services</a
        >
        <a href="/contact" class="hover:bg-gray-700 px-3 py-2 rounded-md"
          >Contact</a
        >
      </div>

      <div class="md:hidden flex items-center">
        <button @click="toggleMenu" class="text-white focus:outline-none">
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16"
            ></path>
          </svg>
        </button>
      </div>
    </div>

    <div v-if="isMenuOpen" class="md:hidden bg-gray-700 px-4 py-2">
      <a href="/" class="block px-3 py-2 rounded-md">Home</a>
      <a href="/about" class="block px-3 py-2 rounded-md">About</a>
      <a href="/services" class="block px-3 py-2 rounded-md">Services</a>
      <a href="/contact" class="block px-3 py-2 rounded-md">Contact</a>
    </div>
  </nav>
</template>

<style scoped>
nav {
  background-color: #2d3748;
}
</style>
