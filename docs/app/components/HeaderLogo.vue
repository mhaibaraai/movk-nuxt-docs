<script lang="ts" setup>
const config = useRuntimeConfig().public
const { header } = useAppConfig()
const { localePath } = useMovkI18n()

const logoTo = computed(() => header.to?.startsWith('/') ? localePath(header.to) : header.to)
</script>

<template>
  <div class="flex items-center gap-3 min-w-0" aria-label="Site Logo">
    <NuxtLink :to="logoTo" class="font-display text-xl font-bold tracking-tight text-highlighted shrink-0 rounded-sm outline-primary/25 focus-visible:outline-3" aria-label="Movk Nuxt Docs">
      Movk Nuxt Docs<span class="text-primary">.</span>
    </NuxtLink>

    <span class="kicker truncate">v{{ config.version }}</span>
  </div>
</template>
