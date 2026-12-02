<template>
  <section id="experience" class="section">
    <div class="container">
      <SectionChip tString="experience" />

      <ol class="timeline">
        <li v-for="exp in sortedExperiences" :key="exp.id" class="timeline-item">
          <span class="dot" :class="{ current: exp.current }" />

          <component
            :is="exp.link ? 'a' : 'div'"
            :href="exp.link"
            target="_blank"
            rel="noopener"
            class="card exp-card"
            :class="{ 'card-link': exp.link }"
          >
            <div class="exp-head">
              <img :src="getLogo(exp.logo)" :alt="exp.company" class="logo" />
              <div class="exp-title">
                <h3 class="role">{{ exp.role }}</h3>
                <div class="company muted">{{ exp.company }}</div>
              </div>
              <div class="exp-meta">
                <span v-if="exp.current" class="current-badge">{{ $t('current') }}</span>
                <span class="period">{{ exp.period }}</span>
              </div>
            </div>

            <ul class="description muted">
              <li v-for="(item, i) in exp.description" :key="i">{{ item }}</li>
            </ul>
          </component>
        </li>
      </ol>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import SectionChip from 'src/components/SectionChip.vue'
import type { Experience } from 'src/types/Experience'

const props = defineProps<{
  experiences: Experience[]
}>()

const getLogo = (logo: string): string => new URL(`../assets/${logo}`, import.meta.url).href

const sortedExperiences = computed(() => [...props.experiences].sort((a, b) => b.id - a.id))
</script>

<style scoped>
.timeline {
  list-style: none;
  margin: 0;
  padding: 0 0 0 28px;
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 6px;
  top: 8px;
  bottom: 8px;
  width: 2px;
  background: var(--border);
}

.timeline-item {
  position: relative;
}

.dot {
  position: absolute;
  left: -28px;
  top: 28px;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--bg);
  border: 2px solid var(--text-muted);
}

.dot.current {
  border-color: var(--accent);
  background: var(--accent);
}

.exp-card {
  display: block;
  padding: 22px 24px;
}

.exp-head {
  display: flex;
  align-items: center;
  gap: 14px;
}

.logo {
  width: 44px;
  height: 44px;
  flex: none;
  object-fit: contain;
  border-radius: 10px;
  background: #fff;
  border: 1px solid var(--border);
  padding: 4px;
}

.exp-title {
  flex: 1;
  min-width: 0;
}

.role {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 700;
  line-height: 1.3;
}

.company {
  font-size: 0.92rem;
}

.exp-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 4px;
  text-align: right;
}

.period {
  font-size: 0.85rem;
  color: var(--text-muted);
  white-space: nowrap;
}

.current-badge {
  padding: 2px 10px;
  border-radius: 999px;
  background: var(--accent-soft);
  color: var(--accent);
  font-size: 0.75rem;
  font-weight: 700;
}

.description {
  margin: 16px 0 0;
  padding-left: 18px;
  line-height: 1.7;
  font-size: 0.95rem;
}

@media (max-width: 599px) {
  .timeline {
    padding-left: 22px;
  }

  .timeline::before {
    left: 4px;
  }

  .dot {
    left: -22px;
  }

  .exp-card {
    padding: 18px;
  }

  .exp-head {
    flex-wrap: wrap;
  }

  .exp-meta {
    width: 100%;
    flex-direction: row-reverse;
    justify-content: flex-end;
    align-items: center;
    gap: 10px;
  }
}
</style>
