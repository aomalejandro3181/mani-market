<template>
  <section id="reposteria" class="p-6 lg:p-24 bg-surface">
    <div class="grid grid-cols-1 md:grid-cols-12 gap-6 lg:gap-8">

      <!-- Repostería (featured large) -->
      <div
        class="md:col-span-7 bg-tertiary-fixed border-[4px] border-black p-6 lg:p-8 neobrutal-shadow relative group"
      >
        <div class="flex justify-between items-start mb-8 lg:mb-12">
          <h2 class="font-h1 text-[40px] lg:text-h1 text-black uppercase leading-none">Repostería</h2>
          <span class="material-symbols-outlined text-5xl lg:text-6xl text-on-tertiary-fixed-variant">cake</span>
        </div>
        <p class="font-body-lg text-body-lg text-black mb-8 max-w-md">
          Harinas especiales, coberturas de chocolate premium y decoraciones que harán brillar tus creaciones.
        </p>
        <button
          class="bg-black text-white px-8 py-3 font-ui-button uppercase neobrutal-shadow-active border-[2px] border-black"
        >
          Explorar
        </button>

        <!-- Decorative image (desktop only) -->
        <div
          class="absolute -right-4 -bottom-4 w-32 h-32 hidden lg:block overflow-hidden border-[3px] border-black rotate-12 neobrutal-shadow"
        >
          <img
            src="https://lh3.googleusercontent.com/aida-public/AB6AXuCpVsyPBhJKCo5jOirDDVA8IcqMv7S9uR77S9dj-3hVQeHNJM9AJWNxkQ1E9UOG3lHm1YCiAs61I9PzIFZamDwDxKiWoU23abXG4MmHobnrsClMKRx1LjpOy44j7xQ_3Erqxc9XImn_T4_MgeXeoyt6U2NH046rFVhqNExAf-nJydnSQ2DbO64s_09JLHyvVQ0OvAHq4fcdYGCifGEHBSgQVw7ONAe7TlhrrNel5z7Unh3aZfHTr370lRylkvAd1h8EB9FjCW2LzIo"
            alt="Ingredientes de repostería"
            class="w-full h-full object-cover"
          />
        </div>
      </div>

      <!-- Condimentos Naturales -->
      <div id="condimentos" class="md:col-span-5 bg-secondary-fixed border-[4px] border-black p-6 lg:p-8 neobrutal-shadow">
        <div class="bg-white border-[3px] border-black inline-block px-4 py-1 mb-6 rotate-2">
          <span class="font-label-bold text-label-bold">100% PURO</span>
        </div>
        <h2 class="font-h2 text-[36px] lg:text-h2 text-black uppercase mb-6 leading-none">Condimentos</h2>
        <p class="font-body-md text-body-md text-black mb-8">
          Especias de todo el mundo, molidas en el momento para conservar todo su aroma y potencia.
        </p>
        <div class="border-t-[3px] border-black pt-6 flex justify-between items-center">
          <span class="font-h3 text-h3">Natural</span>
          <span class="material-symbols-outlined text-4xl">eco</span>
        </div>
      </div>

      <!-- Golosinas -->
      <div id="dulces" class="md:col-span-4 bg-primary-fixed border-[4px] border-black p-6 lg:p-8 neobrutal-shadow">
        <h3 class="font-h3 text-h3 text-black uppercase mb-4">Golosinas</h3>
        <p class="font-body-md text-body-md text-black mb-6">
          El rincón más dulce con los clásicos de siempre y novedades importadas.
        </p>
        <div class="w-full h-40 border-[3px] border-black mb-6 overflow-hidden">
          <img
            src="https://lh3.googleusercontent.com/aida-public/AB6AXuBUb9ovZolm9veSkibuxS1BNRyRBeR3mTqYL0Uc00eqFn1gTkef4Uv5RujnWUAUWvDi6nFhoe8VB0tMQwX072M4AkNK6yd-Tsh6DqhfbVX048R3hjuPQXZwKn2quwt9Z_VDep7yBMyMDxTSlTQCNX7BHCjTfBKJWCeR0qntIHtZFNX8_kQcMpgWV0KVaGoLdrsGLuLTAOhiamlcO0ux5LOpC5Rg6w4MODnQUfpCz9mXKVVpfDsd8X0zwHJ9eSOzN8cD_oevVGyAyaI"
            alt="Surtido de golosinas coloridas"
            class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-300"
          />
        </div>
      </div>

      <!-- Tés & Hebras -->
      <div id="te-frutos" class="md:col-span-4 bg-tertiary-container border-[4px] border-black p-6 lg:p-8 neobrutal-shadow -rotate-1">
        <h3 class="font-h3 text-h3 text-black uppercase mb-4">Tés & Hebras</h3>
        <p class="font-body-md text-body-md text-black mb-6">
          Blends exclusivos para momentos de relax y bienestar total.
        </p>
        <span class="material-symbols-outlined text-8xl block text-center text-on-tertiary-container">
          emoji_food_beverage
        </span>
      </div>

      <!-- Frutos Secos -->
      <div class="md:col-span-4 bg-white border-[4px] border-black p-6 lg:p-8 neobrutal-shadow relative">
        <!-- Offer badge -->
        <div
          class="absolute -top-6 -right-6 bg-error-container border-[3px] border-black p-4 neobrutal-shadow rotate-12"
        >
          <span class="font-label-bold text-label-bold text-on-error-container">OFERTA</span>
        </div>
        <h3 class="font-h3 text-h3 text-black uppercase mb-4">Frutos Secos</h3>
        <p class="font-body-md text-body-md text-black mb-8">
          Nueces, almendras y mix energéticos seleccionados a mano.
        </p>
        <img
          src="https://lh3.googleusercontent.com/aida-public/AB6AXuAyWgcXmihssYdVuMrST0VVsKzcKE9nW91Xg4Dcac2jmd-PIFqMFWHmmEWAJD53q2R023yBpHGs3oPteRP-YUK459vr-R8JkznZ6__ZzOA8cVKkK92-isIwE0xoi8PvG0rBQ3AIIGr862jKy-BKZiHtRZCvrTxosY_Udv8oRzSOAsiucGPgXTnHhifscWr33Gq7ZfQ72n5_tzQkorV9xotjpDP8erz9XLb5RCcSJDvzk9lDutPNYS__z-_1XC4pTqw8swqWBwhd8EI"
          alt="Detalle de nueces y almendras doradas"
          class="w-full h-32 object-cover border-[2px] border-black grayscale hover:grayscale-0 transition-all duration-300"
        />
      </div>

    </div>
  </section>
</template>
