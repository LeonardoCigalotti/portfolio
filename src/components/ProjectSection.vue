<template>
  <section id="project" class="section">
    <div class="container">
      <SectionChip tString="project" />

      <div class="filters" role="tablist">
        <button
          v-for="option in filters"
          :key="option"
          role="tab"
          :aria-selected="filter === option"
          class="filter"
          :class="{ active: filter === option }"
          @click="filter = option"
        >
          {{ $t(option) }}
        </button>
      </div>

      <div v-if="filteredProjects.length" class="projects-grid">
        <article v-for="project in filteredProjects" :key="project.id" class="card project-card">
          <div class="thumb">
            <img :src="getImg(project.img)" :alt="project.title" loading="lazy" />
          </div>

          <div class="body">
            <div class="project-head">
              <h3 class="project-title">{{ project.title }}</h3>
              <span class="tag">{{ $t(project.type) }}</span>
            </div>

            <p class="project-description muted">{{ project.description }}</p>

            <div class="tech-stack">
              <span v-for="tech in project.tech" :key="tech" class="tech">{{ tech }}</span>
            </div>
          </div>

          <div class="links">
            <a :href="`https://github.com/${project.github}`" target="_blank" rel="noopener" class="btn btn-outline">
              <q-icon name="mdi-github" size="18px" />
              {{ $t('code') }}
            </a>
            <a v-if="project.site" :href="project.site" target="_blank" rel="noopener" class="btn btn-primary">
              <q-icon name="open_in_new" size="18px" />
              {{ $t('view_site') }}
            </a>
          </div>
        </article>
      </div>

      <p v-else class="empty muted">{{ $t('noProjects') }}</p>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import SectionChip from 'src/components/SectionChip.vue'
import type { Project, ProjectType } from 'src/types/Project'

const props = defineProps<{
  projects: Project[]
}>()

const filters: ('all' | ProjectType)[] = ['all', 'frontend', 'backend', 'mobile']
const filter = ref<'all' | ProjectType>('all')

const filteredProjects = computed(() =>
  filter.value === 'all' ? props.projects : props.projects.filter((p) => p.type === filter.value)
)

const getImg = (img: string): string => new URL(`../assets/${img}`, import.meta.url).href
</script>

<style scoped>
.filters {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 4px;
  padding: 4px;
  margin-bottom: 28px;
  border: 1px solid var(--border);
  border-radius: 12px;
  background: var(--surface);
}

.filter {
  padding: 8px 16px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: var(--text-muted);
  font: inherit;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}

.filter:hover {
  color: var(--text);
}

.filter.active {
  background: var(--text);
  color: var(--bg);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 300px), 1fr));
  gap: 20px;
}

.project-card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.project-card:hover {
  border-color: color-mix(in srgb, var(--accent) 60%, var(--border));
}

.thumb {
  aspect-ratio: 16 / 10;
  overflow: hidden;
  border-bottom: 1px solid var(--border);
  background: var(--surface-2);
}

.thumb img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top;
  transition: transform 0.4s;
}

.project-card:hover .thumb img {
  transform: scale(1.03);
}

.body {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px 20px 0;
  flex: 1;
}

.project-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}

.project-title {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 700;
}

.project-description {
  margin: 0;
  font-size: 0.93rem;
  line-height: 1.6;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.tech {
  padding: 3px 9px;
  border-radius: 6px;
  border: 1px solid var(--border);
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 0.75rem;
  color: var(--text-muted);
}

.links {
  display: flex;
  gap: 10px;
  padding: 20px;
}

.links .btn {
  flex: 1;
  height: 40px;
  padding: 0 12px;
  font-size: 0.9rem;
}

.empty {
  padding: 40px 0;
}

@media (max-width: 599px) {
  .filters {
    display: flex;
  }

  .filter {
    flex: 1;
    padding: 8px 6px;
    font-size: 0.85rem;
  }
}
</style>
