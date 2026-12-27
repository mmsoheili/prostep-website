<template>
  <div class="min-h-screen bg-white text-[#1d1d1f]">
    <header class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-6xl mx-auto px-6 h-12 flex items-center justify-between text-sm">
        <NuxtLink to="/" class="font-semibold tracking-tight">PROSTEP</NuxtLink>
        <nav class="hidden md:flex gap-8">
          <NuxtLink to="/technology" class="hover:text-gray-500">Technology</NuxtLink>
          <NuxtLink to="/partners" class="hover:text-gray-500">Partners</NuxtLink>
          <NuxtLink to="/investment" class="hover:text-gray-500">Investment</NuxtLink>
        </nav>
        <NuxtLink to="/partners" class="text-[#0071e3] font-medium">Become a Partner</NuxtLink>
      </div>
    </header>

    <section class="pt-24 pb-16 text-center">
      <div class="max-w-4xl mx-auto px-6">
        <h1 class="text-5xl md:text-7xl font-semibold tracking-tight mb-4">Step Like a Pro.</h1>
        <p class="text-xl md:text-2xl text-gray-600 mb-10">90 years of precision manufacturing.</p>
        <div class="flex justify-center gap-4">
          <NuxtLink to="/partners" class="bg-[#0071e3] text-white px-6 py-3 rounded-full text-sm font-medium">Partner with Us</NuxtLink>
          <NuxtLink to="/technology" class="text-[#0071e3] px-6 py-3 text-sm font-medium">Learn more</NuxtLink>
        </div>
      </div>

      <div class="mt-16 max-w-5xl mx-auto px-6">
        <img 
          src="https://prostepsport.com/wp-content/uploads/2026/12/prostep-2-pair-1143x800.webp" 
          alt="PROSTEP" 
          class="w-full max-w-3xl mx-auto object-contain"
          onerror="this.src='https://placehold.co/800x500/e5e7eb/1f2937?text=PROSTEP'"
        />
      </div>
    </section>

    <section class="py-20 bg-[#f5f5f7]">
      <div class="max-w-6xl mx-auto px-6 grid md:grid-cols-3 gap-8">
        <div class="text-center">
          <img src="https://prostepsport.com/wp-content/uploads/2026/12/CLIFF-1-1-800x800.jpg" alt="CLIFF" class="w-full h-64 object-contain mb-6" onerror="this.src='https://placehold.co/400x400/e5e7eb/1f2937?text=CLIFF'" />
          <h3 class="text-2xl font-semibold mb-2">CLIFF</h3>
          <p class="text-gray-600">Built for endurance.</p>
        </div>
        <div class="text-center">
          <img src="https://prostepsport.com/wp-content/uploads/2023/04/VENTO-5.jpg" alt="VENTO" class="w-full h-64 object-contain mb-6" onerror="this.src='https://placehold.co/400x400/e5e7eb/1f2937?text=VENTO'" />
          <h3 class="text-2xl font-semibold mb-2">VENTO</h3>
          <p class="text-gray-600">Engineered for speed.</p>
        </div>
        <div class="text-center">
          <img src="https://prostepsport.com/wp-content/uploads/2026/12/prostep-1-top.webp" alt="PROSTEP" class="w-full h-64 object-contain mb-6" onerror="this.src='https://placehold.co/400x400/e5e7eb/1f2937?text=PROSTEP'" />
          <h3 class="text-2xl font-semibold mb-2">Performance</h3>
          <p class="text-gray-600">Precision at scale.</p>
        </div>
      </div>
    </section>

    <section class="py-24 text-center">
      <h2 class="text-4xl md:text-5xl font-semibold tracking-tight mb-6">Manufacturing you can trust.</h2>
      <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Three generations of expertise. Built for global brands and distributors.</p>
      <NuxtLink to="/partners" class="bg-[#0071e3] text-white px-8 py-3 rounded-full text-sm font-medium">Start a partnership</NuxtLink>
    </section>

    <footer class="py-8 text-center text-xs text-gray-400 border-t">
      <p>PROSTEP · Step Like a Pro</p>
    </footer>
  </div>
</template>

<script setup>
useHead({ title: 'PROSTEP – Step Like a Pro' })
</script>
