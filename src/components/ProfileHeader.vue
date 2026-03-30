<script setup>
import { computed } from 'vue'
import { profile, socials } from '../data/siteData.js'

const hasHero = computed(() => !!profile.heroImageUrl)
</script>

<template>
  <header class="profile-header" :class="{ 'has-hero': hasHero }">

    <!-- ── HERO IMAGE MODE ──────────────────── -->
    <div v-if="hasHero" class="hero-banner">
      <img
        :src="profile.heroImageUrl"
        :alt="profile.handle"
        class="hero-img"
      />
      <div class="hero-fade" />
    </div>

    <!-- ── AVATAR MODE (fallback) ───────────── -->
    <div v-else class="avatar-wrapper">
      <div class="avatar">
        <span v-if="!profile.avatarUrl" class="avatar-placeholder">
          {{ profile.initials }}
        </span>
        <img v-else :src="profile.avatarUrl" :alt="profile.handle" />
      </div>
    </div>

    <!-- ── PROFILE INFO (shared) ────────────── -->
    <div class="profile-info">
      <div class="profile-handle">
        @{{ profile.handle }}
        <span v-if="profile.verified" class="verified-badge">
          <svg viewBox="0 0 12 12" fill="none">
            <path
              d="M2.5 6.2 5 8.5l4.5-5"
              stroke="#0a0a0c"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </span>
      </div>

      <div class="profile-bio">{{ profile.bio }}</div>

      <nav class="social-row" aria-label="Social links">
        <a
          v-for="s in socials"
          :key="s.label"
          :href="s.url"
          class="social-icon"
          target="_blank"
          rel="noopener"
          :title="s.label"
          :aria-label="s.label"
          v-html="s.icon"
        />
      </nav>
    </div>
  </header>
</template>

<style scoped>
.profile-header {
  text-align: center;
  margin-bottom: 32px;
}

/* ═══════════════════════════════════════════
   HERO IMAGE MODE
   ═══════════════════════════════════════════ */
.hero-banner {
  position: relative;
  width: calc(100% + 40px);       /* bleed past the app-shell padding */
  margin-left: -20px;
  margin-top: -48px;               /* bleed past the app-shell top padding */
  margin-bottom: 0;
  border-radius: 24px 24px 0 0;
  overflow: hidden;
}

.hero-img {
  display: block;
  width: 100%;
  aspect-ratio: 3 / 4;
  max-height: 520px;
  object-fit: cover;
  object-position: top center;
}

/* Gradient fade from image → page background */
.hero-fade {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 50%;
  background: linear-gradient(
    to top,
    var(--bg-primary) 0%,
    rgba(10, 10, 12, 0.85) 30%,
    rgba(10, 10, 12, 0.4) 60%,
    transparent 100%
  );
  pointer-events: none;
}

/* When hero is active, overlap the profile info on top of the fade */
.has-hero .profile-info {
  position: relative;
  margin-top: -120px;
  z-index: 2;
}

/* ═══════════════════════════════════════════
   AVATAR MODE (fallback when no hero image)
   ═══════════════════════════════════════════ */
.avatar-wrapper {
  position: relative;
  width: 96px;
  height: 96px;
  margin: 0 auto 16px;
}

.avatar-wrapper::before {
  content: '';
  position: absolute;
  inset: -3px;
  border-radius: 50%;
  background: conic-gradient(
    from 45deg,
    var(--accent),
    #8b6cc7,
    var(--accent),
    #c7956c,
    var(--accent)
  );
  animation: ring-spin 8s linear infinite;
}

@keyframes ring-spin {
  to { transform: rotate(360deg); }
}

.avatar {
  position: relative;
  width: 96px;
  height: 96px;
  border-radius: 50%;
  background: var(--bg-card);
  border: 3px solid var(--bg-primary);
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.avatar-placeholder {
  font-size: 36px;
  font-weight: 700;
  color: var(--accent);
  font-family: var(--font-display);
}

/* ═══════════════════════════════════════════
   SHARED PROFILE INFO
   ═══════════════════════════════════════════ */
.profile-handle {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
  letter-spacing: 0.02em;
  margin-bottom: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.has-hero .profile-handle {
  color: rgba(255, 255, 255, 0.85);
  text-shadow: 0 1px 6px rgba(0, 0, 0, 0.5);
}

.verified-badge {
  display: inline-flex;
  width: 18px;
  height: 18px;
  background: var(--accent);
  border-radius: 50%;
  align-items: center;
  justify-content: center;
}

.verified-badge svg {
  width: 11px;
  height: 11px;
}

.profile-bio {
  font-family: var(--font-display);
  font-size: 22px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 20px;
  line-height: 1.2;
}

.has-hero .profile-bio {
  text-shadow: 0 1px 8px rgba(0, 0, 0, 0.6);
}

/* ── Social row ──────────────────────────── */
.social-row {
  display: flex;
  justify-content: center;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 28px;
}

.social-icon {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--bg-card);
  border: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-secondary);
  text-decoration: none;
  transition: all var(--transition);
}

.has-hero .social-icon {
  background: rgba(0, 0, 0, 0.4);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border-color: rgba(255, 255, 255, 0.12);
  color: rgba(255, 255, 255, 0.85);
}

.social-icon :deep(svg) {
  width: 20px;
  height: 20px;
  fill: currentColor;
}

.social-icon:hover {
  background: var(--accent-dim);
  border-color: var(--border-accent);
  color: var(--accent);
  transform: translateY(-2px);
  box-shadow: 0 4px 16px var(--accent-glow);
}

/* ── Responsive ──────────────────────────── */
@media (max-width: 480px) {
  .hero-img {
    max-height: 420px;
  }

  .has-hero .profile-info {
    margin-top: -100px;
  }
}
</style>
