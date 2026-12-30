<template>
  <span
    aria-hidden="true"
    class="grid h-full w-full place-items-center bg-[hsl(var(--h)_62%_94%)] text-2xl font-extrabold text-[hsl(var(--h)_55%_38%)] dark:bg-[hsl(var(--h)_32%_17%)] dark:text-[hsl(var(--h)_55%_76%)]"
    :style="{ '--h': placeholderHue(productId) }"
  >
    {{ Array.from(title.trim())[0] }}
  </span>
</template>

<script setup lang="ts">
import { placeholderHue } from '../utils/image'

defineProps<{ productId: number; title: string }>()
</script>
