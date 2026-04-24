<script setup lang="ts">
const email = ref('')

function subscribe() {
  // TODO: conectar con backend/newsletter
  alert(`¡Gracias! Te suscribiste con: ${email.value}`)
  email.value = ''
}

function openWhatsApp() {
  const phone = '5491100000000' // TODO: reemplazar con número real
  const msg = encodeURIComponent('Hola! Quiero hacer un pedido en Mani Market 🥜')
  window.open(`https://wa.me/${phone}?text=${msg}`, '_blank')
}
</script>

<template>
  <section class="bg-primary-container p-6 lg:p-24 flex flex-col items-center text-center">
    <!-- Heading -->
    <h2 class="font-h1 text-[36px] sm:text-[48px] lg:text-h1 text-black uppercase mb-8 max-w-3xl leading-none">
      ¿Listo para subir el nivel de tus recetas?
    </h2>

    <p class="font-body-lg text-body-lg text-black mb-12 max-w-2xl">
      Atención personalizada para profesionales y amantes de la cocina. Realizamos envíos a todo el país.
    </p>

    <!-- Email form -->
    <form
      class="flex flex-col sm:flex-row gap-4 w-full max-w-2xl"
      @submit.prevent="subscribe"
    >
      <input
        v-model="email"
        type="email"
        placeholder="TU EMAIL AQUÍ"
        class="flex-1 border-[3px] border-black px-6 py-4 font-body-md uppercase neobrutal-shadow focus:outline-none focus:ring-0 bg-white placeholder:text-black/40"
        required
      />
      <button
        type="submit"
        class="bg-black text-white px-8 sm:px-10 py-4 font-ui-button uppercase neobrutal-shadow-lg neobrutal-shadow-active"
      >
        Suscribirse
      </button>
    </form>

    <!-- WhatsApp CTA -->
    <div
      class="mt-16 lg:mt-20 p-6 lg:p-8 border-[4px] border-black bg-secondary-fixed max-w-4xl w-full neobrutal-shadow flex flex-col md:flex-row items-center gap-6 md:gap-8"
    >
      <div class="flex-1 text-left">
        <h4 class="font-h3 text-h3 uppercase mb-2">¡Hablamos por WhatsApp!</h4>
        <p class="font-body-md text-body-md">Hacé tu pedido ahora y recibilo en menos de 24hs.</p>
      </div>
      <button
        class="bg-white border-[3px] border-black px-6 lg:px-8 py-4 flex items-center gap-4 font-ui-button text-xl neobrutal-shadow-active whitespace-nowrap"
        @click="openWhatsApp"
      >
        <span class="material-symbols-outlined">chat</span>
        PEDIR AHORA
      </button>
    </div>
  </section>
</template>
