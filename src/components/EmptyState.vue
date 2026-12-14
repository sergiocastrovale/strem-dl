<script setup lang="ts">
import type { Component } from 'vue'

defineProps<{
  icon: Component
  title: string
  hint: string
}>()
</script>

<template>
  <div class="empty-state">
    <div class="panel">
      <span class="badge"><component :is="icon" :size="24" /></span>
      <p class="lead">{{ title }}</p>
      <p class="hint">{{ hint }}</p>
    </div>
  </div>
</template>

<style scoped>
.empty-state {
  display: grid;
  flex: 1;
  place-items: center;
  padding: 16px;
}

.panel {
  display: flex;
  flex-direction: column;
  gap: 8px;
  align-items: center;
  width: 100%;
  max-width: 420px;
  padding: 32px;
  text-align: center;
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 12px;
}

.badge {
  display: grid;
  place-items: center;
  width: 52px;
  height: 52px;
  margin-bottom: 8px;
  color: var(--accent);
  background: var(--chip);
  border-radius: 50%;
}

p {
  margin: 0;
  line-height: 1.5;
}

.lead {
  font-weight: 600;
}

.hint {
  color: var(--muted);
}
</style>
