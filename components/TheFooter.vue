<script setup lang="ts">
const socialLinks = [
  { label: 'Instagram', href: '#', underline: true },
  { label: 'Facebook', href: '#', underline: false },
  { label: 'WhatsApp', href: '#', underline: false },
]
</script>

<template>
  <footer
    class="w-full border-t-[8px] border-black bg-[#A3E635] py-10 px-6 lg:px-12 flex flex-col md:flex-row justify-between items-center gap-6"
  >
    <!-- Brand -->
    <div class="flex flex-col items-center md:items-start gap-1">
      <h2 class="text-xl font-black italic uppercase font-h1 text-black">MANI MARKET</h2>
      <p class="font-label-bold text-label-bold text-black">
        © {{ new Date().getFullYear() }} MANI MARKET. ALL RIGHTS RESERVED.
      </p>
    </div>

    <!-- Social links -->
    <div class="flex gap-6 lg:gap-8">
      <a
        v-for="link in socialLinks"
        :key="link.label"
        :href="link.href"
        class="font-label-bold text-label-bold text-black hover:skew-x-2 transition-transform cursor-pointer"
        :class="link.underline ? 'underline decoration-[3px]' : ''"
      >
        {{ link.label }}
      </a>
    </div>

    <!-- Location -->
    <div class="flex items-center gap-2">
      <span class="font-label-bold text-label-bold text-black">Ubicación: Buenos Aires</span>
      <span class="material-symbols-outlined text-black text-xl">location_on</span>
    </div>
  </footer>
</template>
