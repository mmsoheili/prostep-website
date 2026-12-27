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
        <h1 class="text-5xl font-bold mb-4">Partner with PROSTEP</h1>
        <p class="text-2xl text-sky">Built for Scale</p>
        <p class="mt-6 text-lg max-w-3xl mx-auto">90 years of manufacturing expertise. Reliable production capacity for distributors and brands worldwide.</p>
      </div>
    </section>

    <section class="py-16">
      <div class="container mx-auto px-6">
        <div class="grid md:grid-cols-4 gap-6 mb-16">
          <div class="text-center p-6">
            <h3 class="font-bold text-navy text-lg">Scalable Production</h3>
            <p class="text-sm text-gray-600 mt-2">Capacity designed for wholesale volumes</p>
          </div>
          <div class="text-center p-6">
            <h3 class="font-bold text-navy text-lg">Consistent Quality</h3>
            <p class="text-sm text-gray-600 mt-2">Controlled processes across every batch</p>
          </div>
          <div class="text-center p-6">
            <h3 class="font-bold text-navy text-lg">Global Support</h3>
            <p class="text-sm text-gray-600 mt-2">Dedicated partnership team</p>
          </div>
          <div class="text-center p-6">
            <h3 class="font-bold text-navy text-lg">Verified Technology</h3>
            <p class="text-sm text-gray-600 mt-2">Proven performance materials</p>
          </div>
        </div>

        <div class="max-w-2xl mx-auto bg-gray-50 p-8 rounded-xl">
          <h2 class="text-2xl font-bold text-navy mb-6 text-center">Request Partnership</h2>
          <form class="space-y-4" @submit.prevent="submitForm">
            <input v-model="form.name" type="text" placeholder="Full Name *" required class="w-full p-3 border rounded" />
            <input v-model="form.company" type="text" placeholder="Company Name *" required class="w-full p-3 border rounded" />
            <input v-model="form.email" type="email" placeholder="Email *" required class="w-full p-3 border rounded" />
            <input v-model="form.phone" type="tel" placeholder="Phone with country code *" required class="w-full p-3 border rounded" />
            <select v-model="form.country" required class="w-full p-3 border rounded">
              <option value="">Select Country *</option>
              <option>Germany</option>
              <option>Turkey</option>
              <option>France</option>
              <option>Saudi Arabia</option>
              <option>UAE</option>
              <option>Other</option>
            </select>
            <select v-model="form.type" required class="w-full p-3 border rounded">
              <option value="">Partnership Type *</option>
              <option>Distributor</option>
              <option>Retailer</option>
              <option>Importer</option>
              <option>Other</option>
            </select>
            <textarea v-model="form.message" placeholder="Additional information" rows="4" class="w-full p-3 border rounded"></textarea>
            <button type="submit" class="w-full bg-sky text-navy font-bold py-4 rounded-lg">Submit Partnership Request</button>
          </form>
          <p v-if="submitted" class="mt-4 text-green-600 text-center font-semibold">Thank you! Your request has been received. We will contact you shortly.</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
const form = reactive({
  name: '',
  company: '',
  email: '',
  phone: '',
  country: '',
  type: '',
  message: ''
})
const submitted = ref(false)

const submitForm = () => {
  console.log('Partnership form submitted:', form)
  submitted.value = true
}

useHead({ title: 'Become a Partner – PROSTEP' })
</script>
