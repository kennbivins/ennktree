<script setup>
defineProps({
  name: String,
  price: String,
  originalPrice: String,
  image: String,
  url: String,
  delay: { type: Number, default: 0 },
})
</script>

<template>
  <a
    :href="url"
    target="_blank"
    rel="noopener"
    class="product-card"
    :style="{ animationDelay: `${delay}s` }"
  >
    <div class="product-img">
      <span v-if="!image" class="product-img-placeholder">&#9634;</span>
      <img v-else :src="image" :alt="name" />
    </div>
    <div class="product-meta">
      <div class="product-name">{{ name }}</div>
      <div class="product-price">
        ${{ price }}
        <span v-if="originalPrice" class="original">${{ originalPrice }}</span>
      </div>
    </div>
  </a>
</template>

<style scoped>
.product-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  text-decoration: none;
  color: inherit;
  transition: all var(--transition);
  animation: card-in 0.4s ease both;
}

.product-card:hover {
  border-color: var(--border-accent);
  transform: translateY(-2px);
  box-shadow: var(--shadow-card);
}

.product-img {
  width: 100%;
  aspect-ratio: 1;
  background: var(--bg-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.product-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.product-img-placeholder {
  font-size: 40px;
  opacity: 0.15;
}

.product-meta {
  padding: 12px;
}

.product-name {
  font-size: 13px;
  font-weight: 600;
  line-height: 1.3;
  margin-bottom: 4px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.product-price {
  font-size: 14px;
  font-weight: 700;
  color: var(--accent);
}

.product-price .original {
  text-decoration: line-through;
  color: var(--text-muted);
  font-weight: 400;
  font-size: 12px;
  margin-left: 4px;
}
</style>
