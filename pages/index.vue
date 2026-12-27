<template>
  <div class="min-h-screen bg-white text-navy">
    <header class="bg-navy text-white sticky top-0 z-50">
      <div class="container mx-auto px-6 py-4 flex justify-between items-center">
        <NuxtLink to="/" class="text-2xl font-bold tracking-wider">PROSTEP</NuxtLink>
        <nav class="hidden md:flex space-x-8 text-sm">
          <NuxtLink to="/technology" class="hover:text-sky">Technology</NuxtLink>
          <NuxtLink to="/partners" class="hover:text-sky">Partners</NuxtLink>
          <NuxtLink to="/investment" class="hover:text-sky">Investment</NuxtLink>
        </nav>
        <NuxtLink to="/partners" class="bg-sky text-navy px-5 py-2 rounded font-semibold text-sm">Become a Partner</NuxtLink>
      </div>
    </header>

    <section class="bg-navy text-white py-16 md:py-24">
      <div class="container mx-auto px-6 grid md:grid-cols-2 gap-10 items-center">
        <div>
          <h1 class="text-5xl md:text-7xl font-bold mb-6">STEP LIKE A PRO</h1>
          <p class="text-xl md:text-2xl text-sky mb-8">90 Years of Performance Manufacturing</p>
          <NuxtLink to="/partners" class="bg-sky text-navy px-8 py-4 rounded-lg font-semibold text-lg inline-block">Partner with Us</NuxtLink>
        </div>
        <div>
          <img src="https://prostepsport.com/wp-content/uploads/2026/12/prostep-1-top.webp" alt="PROSTEP Performance" class="rounded-2xl w-full object-cover" loading="lazy" />
        </div>
      </div>
    </section>

    <section class="py-16">
      <div class="container mx-auto px-6">
        <h2 class="text-4xl font-bold text-center mb-12">Featured Products</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div class="bg-white rounded-xl shadow-sm overflow-hidden border">
            <img src="https://prostepsport.com/wp-content/uploads/2026/12/CLIFF-1-1-800x800.jpg" alt="CLIFF 1" class="w-full h-64 object-cover" loading="lazy" />
            <div class="p-6">
              <h3 class="font-bold text-xl text-navy">CLIFF 1</h3>
              <p class="text-gray-600 mt-2">High-performance outdoor model</p>
            </div>
          </div>
          <div class="bg-white rounded-xl shadow-sm overflow-hidden border">
            <img src="https://prostepsport.com/wp-content/uploads/2023/04/VENTO-5.jpg" alt="VENTO" class="w-full h-64 object-cover" loading="lazy" />
            <div class="p-6">
              <h3 class="font-bold text-xl text-navy">VENTO</h3>
              <p class="text-gray-600 mt-2">Breathable running series</p>
            </div>
          </div>
          <div class="bg-white rounded-xl shadow-sm overflow-hidden border">
            <img src="https://prostepsport.com/wp-content/uploads/2026/12/prostep-2-pair-1143x800.webp" alt="PROSTEP Pair" class="w-full h-64 object-cover" loading="lazy" />
            <div class="p-6">
              <h3 class="font-bold text-xl text-navy">Performance Pair</h3>
              <p class="text-gray-600 mt-2">Designed for scale and consistency</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="py-16 bg-gray-50 text-center">
      <h2 class="text-4xl font-bold mb-6">Performance Technologies Built for Scale</h2>
      <NuxtLink to="/technology" class="text-sky font-semibold text-lg">Explore Technology →</NuxtLink>
    </section>

    <footer class="bg-gray-900 text-gray-400 py-12 text-center">
      <p class="text-white font-bold text-xl">PROSTEP</p>
      <p>Step Like a Pro</p>
    </footer>
  </div>
</template>

<script setup>
useHead({ title: 'PROSTEP – Step Like a Pro' })
</script>
