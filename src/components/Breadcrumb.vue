<script setup lang="ts">
import { defineProps } from "vue";

interface BreadcrumbItem {
  label: string;
  href?: string;
}

defineProps<{
  items: BreadcrumbItem[];
}>();
</script>
<template>
  <nav class="flex items-center text-sm text-gray-600" aria-label="Breadcrumb">
    <ol class="inline-flex items-center space-x-1">
      <li
        v-for="(item, index) in items"
        :key="index"
        class="inline-flex items-center"
      >
        <template v-if="index !== 0">
          <svg
            class="w-3 h-3 mx-2 text-gray-400"
            fill="currentColor"
            viewBox="0 0 20 20"
          >
            <path
              fill-rule="evenodd"
              d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 111.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z"
              clip-rule="evenodd"
            />
          </svg>
        </template>
        <a
          v-if="item.href"
          :href="item.href"
          class="text-blue-600 hover:underline"
        >
          {{ item.label }}
        </a>
        <span v-else>{{ item.label }}</span>
      </li>
    </ol>
  </nav>
</template>