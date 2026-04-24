<template>
  <section
    id="hero"
    class="bg-primary-container min-h-[870px] flex flex-col md:flex-row items-center justify-center px-6 lg:px-48 py-20 gap-12 overflow-hidden relative"
  >
    <!-- Text content -->
    <div class="z-10 flex-1">
      <div
        class="inline-block bg-tertiary-container border-[3px] border-black px-4 py-1 mb-6 -rotate-2 neobrutal-shadow"
      >
        <span class="font-label-bold text-label-bold text-on-tertiary-container uppercase">¡Sabor Explosivo!</span>
      </div>

      <h1
        class="font-display text-[56px] sm:text-[72px] lg:text-display leading-[90%] tracking-[-0.04em] font-black text-black mb-8 uppercase"
      >
        TODO LO QUE
        <span class="bg-secondary-container px-2 border-[3px] border-black inline-block rotate-1">
          TU COCINA
        </span>
        NECESITA
      </h1>

      <p class="font-body-lg text-body-lg text-black mb-10 max-w-lg leading-tight">
        Materia prima de alta calidad para repostería, condimentos naturales y los frutos secos más frescos del mercado.
      </p>

      <div class="flex flex-wrap gap-6">
        <button
          class="bg-secondary-container text-black border-[3px] border-black px-8 sm:px-10 py-4 font-ui-button text-xl uppercase neobrutal-shadow-lg neobrutal-shadow-active"
        >
          Ver Catálogo
        </button>
        <button
          class="bg-white text-black border-[3px] border-black px-8 sm:px-10 py-4 font-ui-button text-xl uppercase neobrutal-shadow-lg neobrutal-shadow-active"
        >
          Promociones
        </button>
      </div>
    </div>

    <!-- Image block -->
    <div class="flex-1 relative w-full h-[400px] md:h-[500px]">
      <!-- Background decorative card -->
      <div
        class="absolute top-0 right-0 w-full h-full bg-tertiary-fixed border-[4px] border-black rotate-3 neobrutal-shadow"
      />

      <!-- Hero image -->
      <img
        src="https://lh3.googleusercontent.com/aida-public/AB6AXuBfMHdWuFz1dZXFRpKq73l0BG5UE6K2esr7HGtYj_a7_MYXWRQpSBVXYFcc-cqtNKu9VOaikUhMZp1uqEAhHeXwgYTJIuOckIcY-os7ac4VrvrOaUQyF4icpzCxDXPHuARa8ZpDqaI-3al8aFJZiG600PsuhtiCAJnUUydUes3H7hyRuV_jkcRo8j06qsmTiejtcEO6EIIHFl1Li95UR7RE5DlnySQIL5Gvzj3dYdsl6Ge0oANZvNjghb2SC4hi5rtRUeJjlqWmc88"
        alt="Frutos secos premium – nueces y almendras sobre fondo amarillo"
        class="absolute inset-0 w-full h-full object-cover border-[4px] border-black -rotate-2 neobrutal-shadow-lg"
      />

      <!-- Star badge -->
      <div
        class="absolute -bottom-10 -left-10 bg-secondary-fixed p-6 border-[3px] border-black neobrutal-shadow -rotate-6"
      >
        <span class="material-symbols-outlined text-5xl">star_rate</span>
      </div>
    </div>
  </section>
</template>
