<template>
  <q-layout view="hHh lpR fff">
    <q-header class="nav" :class="{ scrolled }">
      <div class="container nav-inner">
        <a href="#hero" class="brand" @click.prevent="go('hero')">
          <BrandLogo />
          <span class="brand-name">Leonardo Cigalotti</span>
        </a>

        <nav class="nav-links gt-sm">
          <a
            v-for="link in linksList"
            :key="link.keyName"
            :href="`#${link.keyName}`"
            :class="{ active: active === link.keyName }"
            @click.prevent="go(link.keyName)"
          >
            {{ link.title }}
          </a>
        </nav>

        <div class="nav-actions">
          <q-btn flat round dense icon="translate" :aria-label="$t('language')">
            <q-tooltip>{{ $t('language') }}</q-tooltip>
            <q-menu anchor="bottom right" self="top right" class="lang-menu">
              <q-list dense>
                <q-item
                  v-for="lang in languages"
                  :key="lang.value"
                  clickable
                  v-close-popup
                  :active="locale === lang.value"
                  active-class="lang-active"
                  @click="setLanguage(lang.value)"
                >
                  <q-item-section>{{ lang.label }}</q-item-section>
                </q-item>
              </q-list>
            </q-menu>
          </q-btn>

          <q-btn
            flat
            round
            dense
            :icon="isDark ? 'light_mode' : 'dark_mode'"
            :aria-label="isDark ? $t('lightMode') : $t('darkMode')"
            @click="toggleDark"
          >
            <q-tooltip>{{ isDark ? $t('lightMode') : $t('darkMode') }}</q-tooltip>
          </q-btn>

          <q-btn
            flat
            round
            dense
            icon="menu"
            class="lt-md"
            aria-label="Menu"
            @click="drawerOpen = true"
          />
        </div>
      </div>
    </q-header>

    <q-drawer v-model="drawerOpen" side="right" overlay behavior="mobile" :width="260" class="drawer">
      <div class="drawer-head">
        <BrandLogo />
        <q-btn flat round dense icon="close" aria-label="Fechar" @click="drawerOpen = false" />
      </div>
      <nav class="drawer-links">
        <a
          v-for="link in linksList"
          :key="link.keyName"
          :href="`#${link.keyName}`"
          :class="{ active: active === link.keyName }"
          @click.prevent="go(link.keyName)"
        >
          {{ link.title }}
        </a>
      </nav>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>

    <footer class="footer">
      <div class="container footer-inner">
        <span>© {{ new Date().getFullYear() }} Leonardo Cigalotti</span>
        <span class="muted">Vue 3 · TypeScript · Quasar</span>
      </div>
    </footer>
  </q-layout>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useQuasar } from 'quasar'
import BrandLogo from 'src/components/BrandLogo.vue'
import { useI18n } from 'vue-i18n'
import type { Language, NavLink } from 'src/types/Navigation'

const active = ref<string>('hero')
const drawerOpen = ref<boolean>(false)
const scrolled = ref<boolean>(false)

const quasar = useQuasar()
const { locale, t } = useI18n()

const isDark = computed<boolean>(() => quasar.dark.isActive)

const languages: { value: Language; label: string }[] = [
  { value: 'pt', label: 'Português' },
  { value: 'en', label: 'English' },
  { value: 'es', label: 'Español' },
]

function toggleDark(): void {
  quasar.dark.set(!isDark.value)
}

function setLanguage(lang: Language): void {
  locale.value = lang
}

function go(id: string): void {
  drawerOpen.value = false
  active.value = id
  document.getElementById(id)?.scrollIntoView()
}

const linksList = computed<NavLink[]>(() => [
  { title: t('about'), keyName: 'about' },
  { title: t('experience'), keyName: 'experience' },
  { title: t('project'), keyName: 'project' },
  { title: t('skill'), keyName: 'skill' },
  { title: t('education'), keyName: 'education' },
  { title: t('contact'), keyName: 'contact' },
])

let observer: IntersectionObserver | undefined
let revealObserver: IntersectionObserver | undefined

function onScroll(): void {
  scrolled.value = window.scrollY > 8
}

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) active.value = entry.target.id
      })
    },
    { rootMargin: '-45% 0px -50% 0px' }
  )
  revealObserver = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (!entry.isIntersecting) return
        entry.target.classList.add('visible')
        revealObserver?.unobserve(entry.target)
      })
    },
    { threshold: 0.08 }
  )
  document.querySelectorAll('section[id]').forEach((el) => {
    observer?.observe(el)
    if (el.id !== 'hero') {
      el.classList.add('reveal')
      revealObserver?.observe(el)
    }
  })
  window.addEventListener('scroll', onScroll, { passive: true })
})

onUnmounted(() => {
  observer?.disconnect()
  revealObserver?.disconnect()
  window.removeEventListener('scroll', onScroll)
})
</script>

<style scoped>
.nav {
  height: var(--nav-height);
  background: color-mix(in srgb, var(--bg) 85%, transparent);
  backdrop-filter: blur(10px);
  color: var(--text);
  border-bottom: 1px solid transparent;
  transition: border-color 0.2s;
}

.nav.scrolled {
  border-bottom-color: var(--border);
}

.nav-inner {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 700;
}

.nav-links {
  display: flex;
  gap: 4px;
}

.nav-links a {
  padding: 8px 12px;
  border-radius: 8px;
  font-size: 0.92rem;
  font-weight: 500;
  color: var(--text-muted);
  transition: color 0.2s, background 0.2s;
}

.nav-links a:hover {
  color: var(--text);
}

.nav-links a.active {
  color: var(--text);
  background: var(--surface-2);
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 4px;
  color: var(--text-muted);
}

.drawer-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 18px;
  border-bottom: 1px solid var(--border);
}

.drawer-links {
  display: flex;
  flex-direction: column;
  padding: 12px;
}

.drawer-links a {
  padding: 12px 14px;
  border-radius: 10px;
  font-weight: 500;
  color: var(--text-muted);
}

.drawer-links a.active {
  color: var(--text);
  background: var(--surface-2);
}

.footer {
  border-top: 1px solid var(--border);
  padding: 28px 0;
  font-size: 0.88rem;
}

.footer-inner {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 8px;
}

@media (max-width: 599px) {
  .brand-name {
    display: none;
  }
}
</style>

<style>
.drawer.q-drawer,
.q-drawer.drawer {
  background: var(--surface);
  color: var(--text);
}

.lang-menu {
  border: 1px solid var(--border);
  border-radius: 10px;
  background: var(--surface);
  color: var(--text);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}

.lang-active {
  color: var(--accent);
  font-weight: 600;
}
</style>
