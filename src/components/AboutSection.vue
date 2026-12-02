<template>
  <section id="about" class="section">
    <div class="container">
      <SectionChip tString="about" />

      <div class="about-grid">
        <div class="about-text">
          <p v-for="(paragraph, i) in paragraphs" :key="i" :class="i === 0 ? 'lead' : 'muted'">
            {{ paragraph }}
          </p>
        </div>

        <ul class="stats">
          <li v-for="stat in stats" :key="stat.label" class="card stat">
            <span class="stat-value">{{ stat.value }}</span>
            <span class="stat-label muted">{{ stat.label }}</span>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import SectionChip from 'src/components/SectionChip.vue'
import type { Education } from 'src/types/Education'

const i18n = useI18n()
const { t } = i18n

const paragraphs = computed(() =>
  t('aboutMeDescription')
    .split(/\n\s*\n/)
    .map((p) => p.trim())
    .filter(Boolean)
)

const stats = computed(() => {
  const data = i18n.tm('educations')
  const educations = Array.isArray(data) ? (data as Education[]) : []
  return [
    { value: '2021', label: t('statSince') },
    { value: String(educations.filter((e) => e.ok).length), label: t('statDegrees') },
    { value: t('statFocusValue'), label: t('statFocus') },
  ]
})
</script>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 1.7fr 1fr;
  gap: 56px;
  align-items: start;
}

.about-text p {
  margin: 0 0 18px;
  font-size: 1.02rem;
  line-height: 1.75;
}

.about-text .lead {
  margin-bottom: 28px;
  font-size: clamp(1.25rem, 2.4vw, 1.6rem);
  font-weight: 500;
  line-height: 1.45;
  letter-spacing: -0.01em;
  color: var(--text);
}

.stats {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 14px;
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 22px 24px;
}

.stat-value {
  font-size: 2.4rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1;
}

.stat:first-child .stat-value {
  color: var(--accent);
}

.stat-label {
  font-size: 0.9rem;
}

@media (max-width: 899px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .stats {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 599px) {
  .stats {
    gap: 10px;
  }

  .stat {
    padding: 16px 14px;
  }

  .stat-value {
    font-size: 1.8rem;
  }

  .stat-label {
    font-size: 0.8rem;
  }
}
</style>
