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
  background: #f3f4f6b5;
  border-color: #d1d5dbcb;
  color: #374151;
}

.green {
  background: #a8f3ae;
  border-color: #435243;
  color: #425f57;
}

.orange {
  background: #f6e7d7;
  border-color: #a26727;
  color: #a7624b;
}

.red {
  background: #f6dbdb;
  border-color: #be3e3e;
  color: #7a2222;
}
</style>
