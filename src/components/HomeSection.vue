<template>
  <section id="hero" class="hero">
    <div class="container hero-grid">
      <div class="hero-text">
        <p class="hello">{{ $t('heroHello') }} 👋</p>
        <h1 class="name">Leonardo Cigalotti</h1>

        <p class="role" :class="{ fade: isFading }">
          {{ displayText }}<span class="cursor">|</span>
        </p>

        <p class="intro muted">{{ $t('heroIntro') }}</p>

        <div class="actions">
          <a href="#project" class="btn btn-primary" @click.prevent="scrollTo('project')">
            {{ $t('project') }}
            <q-icon name="arrow_downward" size="18px" />
          </a>
          <a href="#contact" class="btn btn-outline" @click.prevent="scrollTo('contact')">{{ $t('contact') }}</a>
        </div>

        <div class="socials">
          <a href="https://github.com/LeonardoCigalotti" target="_blank" rel="noopener" aria-label="GitHub">
            <q-icon name="mdi-github" size="22px" />
          </a>
          <a href="https://www.linkedin.com/in/leonardo-cigalotti" target="_blank" rel="noopener" aria-label="LinkedIn">
            <q-icon name="mdi-linkedin" size="22px" />
          </a>
        </div>
      </div>

      <div class="hero-photo">
        <img src="../assets/me.jpg" alt="Leonardo Cigalotti" />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { useTypewriter } from 'src/composables/useTypewriter'

const { t } = useI18n()

function scrollTo(id: string): void {
  document.getElementById(id)?.scrollIntoView()
}

const texts = computed<string[]>(() => [
  t('hero.dev'),
  t('hero.junior'),
  t('hero.refactor'),
  t('hero.modern'),
])

const { displayText, isFading, start, stop } = useTypewriter(texts)

watch(texts, () => {
  stop()
  start()
})
</script>

<style scoped>
.hero {
  min-height: calc(100vh - var(--nav-height));
  min-height: calc(100svh - var(--nav-height));
  display: flex;
  align-items: center;
  padding: 48px 0 72px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  align-items: center;
  gap: 56px;
}

.hello {
  margin: 0 0 4px;
  font-size: 1.1rem;
  color: var(--text-muted);
}

.name {
  margin: 0;
  font-size: clamp(2.4rem, 6vw, 4rem);
  font-weight: 800;
  line-height: 1.05;
  letter-spacing: -0.03em;
}

.role {
  margin: 14px 0 0;
  min-height: 1.6em;
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: clamp(1rem, 2.2vw, 1.25rem);
  color: var(--accent);
  transition: opacity 0.2s;
}

.role.fade {
  opacity: 0;
}

.cursor {
  animation: blink 1s steps(1) infinite;
}

.intro {
  max-width: 480px;
  margin: 18px 0 0;
  font-size: 1.05rem;
  line-height: 1.65;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 32px;
}

.socials {
  display: flex;
  gap: 8px;
  margin-top: 28px;
}

.socials a {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border-radius: 10px;
  border: 1px solid var(--border);
  color: var(--text-muted);
  transition: color 0.2s, border-color 0.2s;
}

.socials a:hover {
  color: var(--text);
  border-color: var(--text);
}

.hero-photo {
  justify-self: end;
  width: 100%;
  max-width: 380px;
}

.hero-photo img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: 24px;
  border: 1px solid var(--border);
}

@keyframes blink {
  50% { opacity: 0; }
}

@media (max-width: 1023px) {
  .hero-grid {
    gap: 36px;
  }

  .hero-photo {
    max-width: 300px;
  }
}

@media (max-width: 767px) {
  .hero {
    min-height: auto;
    padding: 32px 0 64px;
  }

  .hero-grid {
    grid-template-columns: 1fr;
  }

  .hero-photo {
    order: -1;
    justify-self: start;
    max-width: 140px;
  }

  .hero-photo img {
    aspect-ratio: 1;
    border-radius: 20px;
  }

  .hello {
    margin-top: 20px;
  }

  .actions .btn {
    flex: 1;
  }
}
</style>
