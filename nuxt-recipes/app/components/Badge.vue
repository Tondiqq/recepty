<script setup lang="ts">
defineProps<{
  variant: "green" | "orange" | "red" | "gray";
}>();
</script>

<template>
  <span :class="variant">
    <slot />
  </span>
</template>

<style scoped>
span {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 12px;
  font-size: 0.875rem;
  border-radius: 9999px;
  font-weight: 500;
  border: 1px solid;
}

.gray {
  background: #f3f4f6;
  border-color: #d1d5db;
  color: #374151;
}

.green {
  background: #d1fae5;
  border-color: #6ee7b7;
  color: #065f46;
}

.orange {
  background: #fed7aa;
  border-color: #fdba74;
  color: #9a3412;
}

.red {
  background: #fecaca;
  border-color: #fca5a5;
  color: #991b1b;
}
</style>
