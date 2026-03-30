<script setup>
defineProps({
  title: String,
  subtitle: String,
  icon: String,
  url: String,
  delay: { type: Number, default: 0 },
})
</script>

<template>
  <a
    :href="url"
    target="_blank"
    rel="noopener"
    class="link-card"
    :style="{ animationDelay: `${delay}s` }"
  >
    <div class="link-card-icon">
      <span v-if="!icon" class="icon-placeholder">&#9634;</span>
      <img v-else :src="icon" :alt="title" />
    </div>
    <div class="link-card-body">
      <div class="link-card-title">{{ title }}</div>
      <div v-if="subtitle" class="link-card-sub">{{ subtitle }}</div>
    </div>
    <div class="link-card-arrow" aria-hidden="true">&#8250;</div>
  </a>
</template>

<style scoped>
.link-card {
  display: flex;
  align-items: center;
  gap: 14px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 14px 16px;
  margin-bottom: 10px;
  text-decoration: none;
  color: inherit;
  transition: all var(--transition);
  animation: card-in 0.4s ease both;
}

.link-card:hover {
  border-color: var(--border-accent);
  background: var(--bg-card-hover);
  transform: translateY(-1px);
  box-shadow: var(--shadow-card);
}

.link-card-icon {
  width: 48px;
  height: 48px;
  min-width: 48px;
  border-radius: var(--radius-sm);
  background: var(--bg-primary);
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.link-card-icon img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.icon-placeholder {
  font-size: 20px;
  opacity: 0.3;
}

.link-card-body {
  flex: 1;
  min-width: 0;
}

.link-card-title {
  font-weight: 700;
  font-size: 14px;
  line-height: 1.3;
  margin-bottom: 2px;
}

.link-card-sub {
  font-size: 12px;
  color: var(--text-secondary);
}

.link-card-arrow {
  color: var(--text-muted);
  font-size: 18px;
  flex-shrink: 0;
  transition: transform var(--transition);
}

.link-card:hover .link-card-arrow {
  color: var(--accent);
  transform: translateX(2px);
}
</style>
