<template>
  <section id="skill" class="section">
    <div class="container">
      <SectionChip tString="skill" />

      <div class="categories">
        <div v-for="category in skills" :key="category.title" class="card category">
          <h3 class="category-title">{{ category.title }}</h3>

          <ul class="skills">
            <li v-for="skill in category.items" :key="skill.id" class="skill">
              <i :class="skill.icon" class="skill-icon" />
              {{ skill.name }}
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import SectionChip from 'src/components/SectionChip.vue'

interface Skill {
  id: string
  name: string
  icon: string
}

interface SkillCategory {
  title: string
  items: Skill[]
}

defineProps<{
  skills: SkillCategory[]
}>()
</script>

<style scoped>
.categories {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.category {
  padding: 22px;
}

.category-title {
  margin: 0 0 16px;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--text-muted);
}

.skills {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  border-radius: 10px;
  background: var(--surface-2);
  font-size: 0.9rem;
  font-weight: 500;
}

.skill-icon {
  font-size: 1.15rem;
}

@media (max-width: 1023px) {
  .categories {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 599px) {
  .categories {
    grid-template-columns: 1fr;
  }
}
</style>
