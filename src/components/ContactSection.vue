<template>
  <section id="contact" class="section">
    <div class="container">
      <SectionChip tString="contact" />

      <div class="card contact-card">
        <p class="contact-text">{{ $t('callMe') }}</p>

        <div class="contact-links">
          <a :href="linkedin" target="_blank" rel="noopener" class="btn btn-primary">
            <q-icon name="mdi-linkedin" size="20px" />
            LinkedIn
          </a>
          <a :href="github" target="_blank" rel="noopener" class="btn btn-outline">
            <q-icon name="mdi-github" size="20px" />
            GitHub
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import SectionChip from 'src/components/SectionChip.vue'

const linkedin = 'https://www.linkedin.com/in/leonardo-cigalotti'
const github = 'https://github.com/LeonardoCigalotti'
</script>

<style scoped>
.contact-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  padding: 32px;
}

.contact-text {
  margin: 0;
  max-width: 460px;
  font-size: 1.15rem;
  font-weight: 600;
  line-height: 1.5;
}

.contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

@media (max-width: 767px) {
  .contact-card {
    flex-direction: column;
    align-items: stretch;
    padding: 24px;
  }

  .contact-links .btn {
    flex: 1;
  }
}
</style>
