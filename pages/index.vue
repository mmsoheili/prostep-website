<template>
  <div class="min-h-screen bg-white text-navy">
    <!-- Header -->
    <header class="bg-navy text-white sticky top-0 z-50">
      <div class="container mx-auto px-6 py-4 flex justify-between items-center">
        <NuxtLink to="/" class="text-2xl font-bold tracking-wider">PROSTEP</NuxtLink>
        <nav class="hidden md:flex space-x-8 text-sm">
          <NuxtLink to="/technology" class="hover:text-sky">Technology</NuxtLink>
          <NuxtLink to="/partners" class="hover:text-sky">Partners</NuxtLink>
          <NuxtLink to="/investment" class="hover:text-sky">Investment</NuxtLink>
          <NuxtLink to="/contact" class="hover:text-sky">Contact</NuxtLink>
        </nav>
        <NuxtLink to="/partners" class="bg-sky text-navy px-5 py-2 rounded font-semibold text-sm">Become a Partner</NuxtLink>
      </div>
    </header>

    <!-- Hero -->
    <section class="bg-navy text-white py-24 md:py-32">
      <div class="container mx-auto px-6 text-center">
        <h1 class="text-5xl md:text-7xl font-bold mb-6">STEP LIKE A PRO</h1>
        <p class="text-xl md:text-2xl text-sky mb-10">90 Years of Performance Manufacturing</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <NuxtLink to="/partners" class="bg-sky text-navy px-8 py-4 rounded-lg font-semibold text-lg">Partner with Us</NuxtLink>
          <NuxtLink to="/technology" class="border border-sky text-sky px-8 py-4 rounded-lg font-semibold text-lg">Explore Technology</NuxtLink>
        </div>
      </div>
    </section>

    <!-- Technology Section -->
    <section class="py-20 bg-gray-50">
      <div class="container mx-auto px-6">
        <h2 class="text-4xl font-bold text-center mb-4">Performance Technologies Built for Scale</h2>
        <p class="text-center text-gray-600 mb-16 max-w-2xl mx-auto">Engineered for consistency, durability, and global production volumes.</p>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
            <h3 class="text-xl font-bold text-navy mb-3">High-Energy Return Midsole</h3>
            <p class="text-gray-600">Responsive cushioning for consistent performance at scale.</p>
          </div>
          <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
            <h3 class="text-xl font-bold text-navy mb-3">Stability Engineered Platform</h3>
            <p class="text-gray-600">Designed for reliable support across diverse markets.</p>
          </div>
          <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
            <h3 class="text-xl font-bold text-navy mb-3">Scalable Precision Manufacturing</h3>
            <p class="text-gray-600">Production capacity built for long-term partnerships.</p>
          </div>
          <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
            <h3 class="text-xl font-bold text-navy mb-3">Breathable Performance Upper</h3>
            <p class="text-gray-600">Engineered materials for comfort and durability.</p>
          </div>
          <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
            <h3 class="text-xl font-bold text-navy mb-3">Grip & Durability System</h3>
            <p class="text-gray-600">Outsole technology for varied terrains and conditions.</p>
          </div>
          <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
            <h3 class="text-xl font-bold text-navy mb-3">Consistent Quality Control</h3>
            <p class="text-gray-600">Rigorous standards across every production batch.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- B2B CTA -->
    <section class="py-20 bg-navy text-white">
      <div class="container mx-auto px-6 text-center">
        <h2 class="text-4xl font-bold mb-6">Partner with PROSTEP</h2>
        <p class="text-xl text-sky mb-10 max-w-2xl mx-auto">Built for distributors, importers, and brands seeking reliable, high-volume manufacturing.</p>
        <NuxtLink to="/partners" class="bg-sky text-navy px-10 py-4 rounded-lg font-semibold text-lg inline-block">Become a Partner</NuxtLink>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="container mx-auto px-6 text-center">
        <p class="text-white font-bold text-xl mb-4">PROSTEP</p>
        <p>Step Like a Pro · 90 Years of Expertise</p>
        <p class="mt-4 text-sm">© 2026 PROSTEP. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
useHead({
  title: 'PROSTEP – Step Like a Pro',
  meta: [
    { name: 'description', content: 'PROSTEP – 90 years of performance sports footwear manufacturing. Partner with us for scalable production.' }
  ]
})
</script>
