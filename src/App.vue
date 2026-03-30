<script setup>
import { ref } from 'vue'
import ProfileHeader from './components/ProfileHeader.vue'
import TabBar from './components/TabBar.vue'
import LinksPanel from './components/LinksPanel.vue'
import ShopPanel from './components/ShopPanel.vue'

const activeTab = ref('Links')
const tabs = ['Links', 'Shop']
</script>

<template>
  <div class="app-shell">
    <ProfileHeader />

    <TabBar
      :tabs="tabs"
      :active="activeTab"
      @update="activeTab = $event"
    />

    <Transition name="fade" mode="out-in">
      <LinksPanel v-if="activeTab === 'Links'" key="links" />
      <ShopPanel v-else key="shop" />
    </Transition>

    <footer class="footer">
      <a href="#">Privacy</a> &middot; <a href="#">Report</a>
    </footer>
  </div>
</template>

<style scoped>
.app-shell {
  position: relative;
  z-index: 1;
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 48px 20px 80px;
}

.footer {
  text-align: center;
  margin-top: 48px;
  padding-top: 24px;
  border-top: 1px solid var(--border);
  font-size: 12px;
  color: var(--text-muted);
}

.footer a {
  color: var(--text-secondary);
  text-decoration: none;
}

.footer a:hover {
  color: var(--accent);
}
</style>
