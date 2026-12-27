<template>
  <div class="min-h-screen bg-white">
    <header class="bg-navy text-white py-4">
      <div class="container mx-auto px-6 flex justify-between">
        <NuxtLink to="/" class="text-2xl font-bold">PROSTEP</NuxtLink>
        <NuxtLink to="/" class="text-sky">← Home</NuxtLink>
      </div>
    </header>
    <section class="py-20 container mx-auto px-6">
      <h1 class="text-5xl font-bold text-navy text-center mb-12">Performance Technologies</h1>
      <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
        <div class="p-8 border rounded-xl">
          <h2 class="text-2xl font-bold text-navy mb-3">High-Energy Return Midsole</h2>
          <p>Responsive cushioning engineered for consistent performance in high-volume production.</p>
        </div>
        <div class="p-8 border rounded-xl">
          <h2 class="text-2xl font-bold text-navy mb-3">Stability Engineered Platform</h2>
          <p>Structural design focused on reliable support and reduced return rates.</p>
        </div>
        <div class="p-8 border rounded-xl">
          <h2 class="text-2xl font-bold text-navy mb-3">Scalable Precision Manufacturing</h2>
          <p>Production systems built to support long-term wholesale partnerships.</p>
        </div>
        <div class="p-8 border rounded-xl">
          <h2 class="text-2xl font-bold text-navy mb-3">Breathable Performance Upper</h2>
          <p>Engineered uppers for comfort, durability, and market versatility.</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
useHead({ title: 'Technology – PROSTEP' })
</script>
