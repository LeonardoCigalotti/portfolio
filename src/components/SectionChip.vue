<template>
  <h2 class="section-title">{{ $t(tString) }}</h2>
</template>

<script setup lang="ts">
defineProps<{
  tString: string
}>()
</script>
