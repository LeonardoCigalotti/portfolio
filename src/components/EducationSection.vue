<template>
  <section id="education" class="section">
    <div class="container">
      <SectionChip tString="education" />

      <div class="education-grid">
        <a
          v-for="edu in sortedEducations"
          :key="edu.id"
          :href="edu.site"
          target="_blank"
          rel="noopener"
          class="card card-link education-card"
        >
          <img :src="getImg(edu.img)" :alt="edu.institution" class="logo" />

          <div class="info">
            <h3 class="degree">{{ edu.degree }}</h3>
            <div class="institution muted">{{ edu.institution }}</div>
            <div class="meta">
              <span class="year">{{ edu.year }}</span>
              <span class="status" :class="{ done: edu.ok }">
                {{ edu.ok ? $t('concluido') : $t('em_andamento') }}
              </span>
            </div>
          </div>

          <q-icon name="north_east" size="18px" class="arrow" />
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import SectionChip from 'src/components/SectionChip.vue'
import type { Education } from 'src/types/Education'

const props = defineProps<{
  educations: Education[]
}>()

const getImg = (img: string): string => new URL(`../assets/${img}`, import.meta.url).href

const sortedEducations = computed(() => [...props.educations].sort((a, b) => b.id - a.id))
</script>

<style scoped>
.education-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.education-card {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding: 22px;
}

.logo {
  width: 56px;
  height: 56px;
  flex: none;
  object-fit: contain;
  border-radius: 12px;
  background: #fff;
  border: 1px solid var(--border);
  padding: 6px;
}

.info {
  flex: 1;
  min-width: 0;
}

.degree {
  margin: 0;
  font-size: 1.02rem;
  font-weight: 700;
  line-height: 1.35;
}

.institution {
  margin-top: 4px;
  font-size: 0.9rem;
}

.meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px;
  margin-top: 12px;
}

.year {
  font-size: 0.85rem;
  color: var(--text-muted);
}

.status {
  padding: 2px 10px;
  border-radius: 999px;
  background: var(--accent-soft);
  color: var(--accent);
  font-size: 0.75rem;
  font-weight: 700;
}

.status.done {
  background: color-mix(in srgb, var(--success) 14%, transparent);
  color: var(--success);
}

.arrow {
  color: var(--text-muted);
  transition: color 0.2s, transform 0.2s;
}

.education-card:hover .arrow {
  color: var(--accent);
  transform: translate(2px, -2px);
}

@media (max-width: 767px) {
  .education-grid {
    grid-template-columns: 1fr;
  }
}
</style>
