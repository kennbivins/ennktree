<script setup>
defineProps({
  title: String,
  description: String,
  image: String,
  url: String,
  tag: String,
  delay: { type: Number, default: 0 },
})
</script>

<template>
  <a
    :href="url"
    target="_blank"
    rel="noopener"
    class="featured-card"
    :style="{ animationDelay: `${delay}s` }"
  >
    <div class="featured-thumb">
      <span v-if="!image" class="thumb-placeholder">&#9634;</span>
      <img v-else :src="image" :alt="title" />
    </div>
    <div class="featured-info">
      <div class="featured-title">{{ title }}</div>
      <div v-if="description" class="featured-desc">{{ description }}</div>
      <div v-if="tag" class="featured-tag">{{ tag }}</div>
    </div>
  </a>
</template>

<style scoped>
.featured-card {
  display: flex;
  gap: 16px;
  background: var(--bg-featured);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 16px;
  margin-bottom: 12px;
  text-decoration: none;
  color: inherit;
  transition: all var(--transition);
  animation: card-in 0.4s ease both;
}

.featured-card:hover {
  border-color: var(--border-accent);
  background: var(--bg-card-hover);
  transform: translateY(-1px);
  box-shadow: var(--shadow-card);
}

.featured-thumb {
  width: 100px;
  min-width: 100px;
  height: 100px;
  border-radius: var(--radius-sm);
  background: var(--bg-card);
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.featured-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.thumb-placeholder {
  font-size: 32px;
  opacity: 0.3;
}

.featured-info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-width: 0;
}

.featured-title {
  font-weight: 700;
  font-size: 15px;
  line-height: 1.3;
  margin-bottom: 6px;
  color: var(--text-primary);
}

.featured-desc {
  font-size: 13px;
  line-height: 1.45;
  color: var(--text-secondary);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.featured-tag {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 11px;
  font-weight: 500;
  color: var(--accent);
  margin-top: 6px;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}
</style>
