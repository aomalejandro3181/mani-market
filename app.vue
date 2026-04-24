<template>
  <div>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>

<style>
/* Material Symbols config */
.material-symbols-outlined {
  font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 48;
}

/* Neo-brutalismo base shadows */
.neobrutal-shadow {
  box-shadow: 6px 6px 0px 0px rgba(0, 0, 0, 1);
}
.neobrutal-shadow-lg {
  box-shadow: 10px 10px 0px 0px rgba(0, 0, 0, 1);
}
.neobrutal-shadow-active:active {
  box-shadow: 0px 0px 0px 0px rgba(0, 0, 0, 1);
  transform: translate(6px, 6px);
}
</style>
