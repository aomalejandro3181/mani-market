<script setup lang="ts">
const items = [
  'Calidad Premium',
  '●',
  'Envío Rápido',
  '●',
  'Precios Mayoristas',
  '●',
  'Stock Permanente',
  '●',
]
</script>

<template>
  <div class="bg-black py-4 border-y-[4px] border-black overflow-hidden flex whitespace-nowrap">
    <!-- Track 1 -->
    <div class="flex animate-marquee shrink-0 items-center gap-12 pr-12">
      <span
        v-for="(item, i) in items"
        :key="`a-${i}`"
        class="font-h2 text-h3 uppercase italic"
        :class="item === '●' ? 'text-white' : 'text-primary-fixed'"
      >
        {{ item }}
      </span>
    </div>
    <!-- Track 2 (duplicate for seamless loop) -->
    <div class="flex animate-marquee shrink-0 items-center gap-12 pr-12">
      <span
        v-for="(item, i) in items"
        :key="`b-${i}`"
        class="font-h2 text-h3 uppercase italic"
        :class="item === '●' ? 'text-white' : 'text-primary-fixed'"
      >
        {{ item }}
      </span>
    </div>
  </div>
</template>
