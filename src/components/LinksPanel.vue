<script setup>
import FeaturedCard from './FeaturedCard.vue'
import LinkCard from './LinkCard.vue'
import { featuredLinks, regularLinks, followLinks } from '../data/siteData.js'
</script>

<template>
  <div>
    <!-- Featured links -->
    <FeaturedCard
      v-for="(link, i) in featuredLinks"
      :key="'f' + i"
      v-bind="link"
      :delay="i * 0.06"
    />

    <!-- Regular links -->
    <LinkCard
      v-for="(link, i) in regularLinks"
      :key="'r' + i"
      v-bind="link"
      :delay="(featuredLinks.length + i) * 0.05"
    />

    <!-- Follow section -->
    <div class="section-header">Follow Us</div>
    <LinkCard
      v-for="(link, i) in followLinks"
      :key="'fl' + i"
      v-bind="link"
      :delay="0"
    />
  </div>
</template>

<style scoped>
.section-header {
  font-family: var(--font-display);
  font-size: 13px;
  font-weight: 700;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin: 28px 0 14px;
  padding-left: 4px;
}
</style>
