<script setup lang="ts">
defineProps<{
  title: string;
  image?: string; // volitelný prop
  prepTime: number;
  difficulty: "easy" | "medium" | "hard";
  servings: number;
  description: string;
}>();

</script>

<template>
  <div class="recipe-card">
    <img v-if="image" :src="image" alt="Fotka jídla" />
<img
  v-else
  src="https://images.unsplash.com/photo-1495521821757-a1efb6729352?w=400"
  alt="Výchozí fotka jídla"
/>

    <div class="info">
      <h3>{{ title }}</h3>

      <div class="label-container">
        <Badge variant="gray">{{ prepTime }} min</Badge>
        <Badge variant="gray">{{ servings }} porcí</Badge>

        <Badge v-if="difficulty === 'easy'" variant="green">
          Snadné
        </Badge>
        <Badge v-else-if="difficulty === 'medium'" variant="orange">
          Střední
        </Badge>
        <Badge v-else variant="red">
          Těžké
        </Badge>
      </div>

      <p>{{ description }}</p>
    </div>
  </div>
</template>

<style scoped>
    .recipe-card {
  max-width: 500px;
  display: flex;
  gap: 20px;
  align-items: flex-start;
  padding: 20px;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  background: #ffffff;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s, box-shadow 0.2s;
}

.recipe-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

img {
  width: 120px;
  height: 120px;
  border-radius: 12px;
  object-fit: cover;
  border: 1px solid #e5e7eb;
}

h3 {
  margin: 0 0 12px;
  font-size: 1.5rem;
  font-weight: 700;
  color: #111827;
}

.label-container {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

p {
  margin: 0;
  font-size: 0.95rem;
  color: #6b7280;
  line-height: 1.5;
}
</style>
