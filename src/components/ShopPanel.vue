<script setup>
import ProductCard from './ProductCard.vue'
import { products } from '../data/siteData.js'
</script>

<template>
  <div class="product-grid">
    <ProductCard
      v-for="(p, i) in products"
      :key="'p' + i"
      v-bind="p"
      :delay="i * 0.04"
    />
  </div>
</template>

<style scoped>
.product-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

@media (min-width: 500px) {
  .product-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
