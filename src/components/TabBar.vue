<script setup>
defineProps({
  tabs: { type: Array, required: true },
  active: { type: String, required: true },
})

const emit = defineEmits(['update'])
</script>

<template>
  <div class="tab-bar" role="tablist">
    <button
      v-for="tab in tabs"
      :key="tab"
      role="tab"
      class="tab-btn"
      :class="{ active: active === tab }"
      :aria-selected="active === tab"
      @click="emit('update', tab)"
    >
      {{ tab }}
    </button>
  </div>
</template>

<style scoped>
.tab-bar {
  display: flex;
  gap: 4px;
  background: var(--bg-card);
  border-radius: 12px;
  padding: 4px;
  margin-bottom: 24px;
  border: 1px solid var(--border);
}

.tab-btn {
  flex: 1;
  padding: 10px 16px;
  font-family: var(--font-body);
  font-size: 14px;
  font-weight: 500;
  border: none;
  border-radius: 9px;
  background: transparent;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all var(--transition);
  letter-spacing: 0.02em;
}

.tab-btn.active {
  background: var(--text-primary);
  color: var(--bg-primary);
  font-weight: 700;
}

.tab-btn:not(.active):hover {
  color: var(--text-primary);
  background: rgba(255, 255, 255, 0.04);
}
</style>
