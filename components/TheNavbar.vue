<script setup lang="ts">
const navLinks = [
  { label: 'Repostería', href: '#reposteria', active: true },
  { label: 'Dulces', href: '#dulces', active: false },
  { label: 'Té & Frutos Secos', href: '#te-frutos', active: false },
  { label: 'Condimentos', href: '#condimentos', active: false },
]

const isMenuOpen = ref(false)

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}
</script>

<template>
  <header
    class="fixed top-0 w-full z-50 bg-white border-b-[3px] border-black neobrutal-shadow flex justify-between items-center h-20 px-6 lg:px-8"
  >
    <!-- Brand -->
    <div class="flex items-center gap-4">
      <NuxtLink to="/" class="flex items-center gap-4">
        <div
          class="h-12 w-12 bg-primary-container border-2 border-black flex items-center justify-center font-display font-black text-2xl leading-none"
        >
          M
        </div>
        <span class="text-2xl font-black italic uppercase tracking-tighter text-black font-h1 hidden sm:block">
          Mani Market
        </span>
      </NuxtLink>
    </div>

    <!-- Desktop Nav -->
    <nav class="hidden md:flex gap-2 lg:gap-4 items-center">
      <a
        v-for="link in navLinks"
        :key="link.href"
        :href="link.href"
        class="font-ui-button text-label-bold uppercase tracking-tighter px-3 py-1 transition-all duration-100 border-2"
        :class="
          link.active
            ? 'bg-primary-container text-black border-black'
            : 'text-black border-transparent hover:bg-primary-container hover:border-black'
        "
      >
        {{ link.label }}
      </a>
    </nav>

    <!-- CTA Button -->
    <div class="flex items-center gap-4">
      <button
        class="bg-secondary-container border-[3px] border-black px-4 py-2 lg:px-6 font-ui-button text-label-bold uppercase neobrutal-shadow neobrutal-shadow-active transition-all hidden sm:block"
      >
        Pedir por WhatsApp
      </button>

      <!-- Hamburger -->
      <button
        class="md:hidden p-2 border-[2px] border-black"
        :aria-expanded="isMenuOpen"
        aria-label="Abrir menú"
        @click="toggleMenu"
      >
        <span class="material-symbols-outlined text-2xl block">
          {{ isMenuOpen ? 'close' : 'menu' }}
        </span>
      </button>
    </div>

    <!-- Mobile Menu -->
    <Transition name="slide-down">
      <div
        v-if="isMenuOpen"
        class="absolute top-full left-0 w-full bg-white border-b-[3px] border-black md:hidden"
      >
        <nav class="flex flex-col p-4 gap-2">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="font-ui-button text-label-bold uppercase tracking-tighter px-4 py-3 border-[2px] border-transparent hover:bg-primary-container hover:border-black transition-all"
            @click="isMenuOpen = false"
          >
            {{ link.label }}
          </a>
          <button
            class="mt-2 bg-secondary-container border-[3px] border-black px-6 py-3 font-ui-button uppercase neobrutal-shadow text-left"
          >
            Pedir por WhatsApp
          </button>
        </nav>
      </div>
    </Transition>
  </header>
</template>

<style scoped>
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.2s ease;
}
.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
