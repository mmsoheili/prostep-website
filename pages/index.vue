<template>
  <div class="min-h-screen bg-[#E8F4F8] text-gray-900 relative overflow-hidden">
    <!-- Header -->
    <header class="relative z-20 px-8 py-6 flex justify-between items-center">
      <div class="text-2xl font-black tracking-tighter">PROSTEP</div>
      <nav class="hidden md:flex gap-10 text-sm font-medium">
        <NuxtLink to="/" class="hover:opacity-70">Men</NuxtLink>
        <NuxtLink to="/" class="hover:opacity-70">Women</NuxtLink>
        <NuxtLink to="/" class="hover:opacity-70">Collections</NuxtLink>
      </nav>
      <div class="w-8"></div>
    </header>

    <!-- Main Hero -->
    <main class="relative min-h-[85vh] flex items-center">
      <!-- Left vertical text -->
      <div class="absolute left-8 top-1/2 -translate-y-1/2 hidden lg:block">
        <div class="flex flex-col items-center gap-4">
          <span class="text-sm font-semibold tracking-widest rotate-180" style="writing-mode: vertical-rl">Discover</span>
          <div class="w-px h-16 bg-black"></div>
          <span class="text-xs text-gray-500 rotate-180" style="writing-mode: vertical-rl">new</span>
        </div>
      </div>

      <!-- Big Logo Text -->
      <div class="absolute left-1/4 top-1/2 -translate-y-1/2 hidden xl:block">
        <h1 class="text-[12rem] font-black leading-none text-white opacity-90 select-none">PRO</h1>
      </div>

      <!-- Product Showcase -->
      <div class="relative z-10 mx-auto flex items-center justify-center">
        <div class="bg-[#0D7377] rounded-3xl p-8 md:p-12 relative">
          <div class="absolute -top-6 left-8 text-white text-6xl font-black">01</div>
          <img 
            src="https://prostepsport.com/wp-content/uploads/2026/12/CLIFF-1-1-800x800.jpg" 
            alt="PROSTEP Product" 
            class="w-72 md:w-96 object-contain drop-shadow-2xl"
          />
        </div>
      </div>

      <!-- Right numbered navigation -->
      <div class="absolute right-8 top-1/2 -translate-y-1/2 hidden md:flex flex-col gap-6 items-center">
        <div class="w-12 h-12 rounded-full border-2 border-black flex items-center justify-center font-bold">1</div>
        <div class="text-2xl font-light text-gray-400">2</div>
        <div class="text-2xl font-light text-gray-400">3</div>
        <div class="text-2xl font-light text-gray-400">4</div>
        <button class="mt-8 w-12 h-12 rounded-full bg-black text-white text-2xl flex items-center justify-center">+</button>
      </div>
    </main>

    <!-- Bottom bar -->
    <div class="absolute bottom-6 left-8 flex items-center gap-4 text-sm">
      <span class="text-gray-500">Available Colors</span>
      <div class="flex gap-2">
        <div class="w-4 h-4 rounded-full bg-red-500"></div>
        <div class="w-4 h-4 rounded-full bg-purple-500"></div>
        <div class="w-4 h-4 rounded-full bg-white border"></div>
        <div class="w-4 h-4 rounded-full bg-blue-500"></div>
      </div>
    </div>

    <div class="absolute bottom-6 right-8 flex gap-4 text-gray-400">
      <span>f</span><span>ig</span><span>x</span>
    </div>
  </div>
</template>

<script setup>
useHead({ title: 'PROSTEP – Discover' })
</script>
