<template>
  <div class="min-h-screen bg-white">
    <header class="bg-navy text-white">
      <div class="container mx-auto px-6 py-4 flex justify-between items-center">
        <NuxtLink to="/" class="text-2xl font-bold">PROSTEP</NuxtLink>
        <NuxtLink to="/" class="text-sky">← Back to Home</NuxtLink>
      </div>
    </header>

    <section class="bg-navy text-white py-20">
      <div class="container mx-auto px-6 text-center">
        <h1 class="text-5xl font-bold mb-4">Grow with PROSTEP</h1>
        <p class="text-2xl text-sky">Strategic Partnership Opportunities</p>
      </div>
    </section>

    <section class="py-16 container mx-auto px-6">
      <div class="grid md:grid-cols-3 gap-6 mb-12">
        <div class="border p-6 rounded-lg">
          <h3 class="font-bold text-navy text-lg">Retail Expansion</h3>
          <p class="text-sm text-gray-600 mt-2">Partnership in expanding store network</p>
        </div>
        <div class="border p-6 rounded-lg">
          <h3 class="font-bold text-navy text-lg">International Expansion</h3>
          <p class="text-sm text-gray-600 mt-2">Entering new markets together</p>
        </div>
        <div class="border p-6 rounded-lg">
          <h3 class="font-bold text-navy text-lg">Product Development</h3>
          <p class="text-sm text-gray-600 mt-2">Co-developing new collections</p>
        </div>
        <div class="border p-6 rounded-lg">
          <h3 class="font-bold text-navy text-lg">Strategic Investment</h3>
          <p class="text-sm text-gray-600 mt-2">Direct investment opportunities</p>
        </div>
        <div class="border p-6 rounded-lg md:col-span-2">
          <h3 class="font-bold text-navy text-lg">Joint Venture</h3>
          <p class="text-sm text-gray-600 mt-2">Collaborative business development</p>
        </div>
      </div>

      <div class="max-w-2xl mx-auto bg-gray-50 p-8 rounded-xl">
        <h2 class="text-2xl font-bold text-navy mb-6 text-center">Express Interest</h2>
        <form class="space-y-4" @submit.prevent="submit">
          <input v-model="form.name" placeholder="Full Name *" required class="w-full p-3 border rounded" />
          <input v-model="form.company" placeholder="Company / Organization *" required class="w-full p-3 border rounded" />
          <input v-model="form.email" type="email" placeholder="Email *" required class="w-full p-3 border rounded" />
          <textarea v-model="form.message" placeholder="Describe your interest *" required rows="5" class="w-full p-3 border rounded"></textarea>
          <button type="submit" class="w-full bg-sky text-navy font-bold py-4 rounded-lg">Submit Interest</button>
        </form>
        <p v-if="done" class="mt-4 text-green-600 text-center">Thank you. We will review your interest and get back to you.</p>
      </div>
    </section>
  </div>
</template>

<script setup>
const form = reactive({ name: '', company: '', email: '', message: '' })
const done = ref(false)
const submit = () => { done.value = true }
useHead({ title: 'Investment & Partnerships – PROSTEP' })
</script>
