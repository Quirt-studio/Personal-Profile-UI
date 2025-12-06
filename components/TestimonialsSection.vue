<template>
  <section class="py-20 md:py-32 bg-dark-navy text-white">
    <div class="container mx-auto px-6">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 md:gap-24">
        
        <!-- Left Column: Title -->
        <div 
          class="flex flex-col justify-center items-start"
          v-motion-slide-visible-bottom
        >
          <div class="mb-8 text-white animate-spin-slow">
            <svg class="w-16 h-16 md:w-24 md:h-24" viewBox="0 0 24 24" fill="currentColor">
               <path d="M12 0L14.59 9.41L24 12L14.59 14.59L12 24L9.41 14.59L0 12L9.41 9.41L12 0Z" />
            </svg>
          </div>
          <h2 class="text-5xl md:text-7xl font-playfair leading-tight">
            What <br />
            Clients Say
          </h2>
        </div>

        <!-- Right Column: Testimonials List -->
        <div class="space-y-16">
          <div 
            v-for="(client, index) in clients" 
            :key="index"
            class="border-l border-gray-700 pl-8 py-2"
            v-motion-slide-visible-bottom
            :delay="index * 200"
          >
            <h3 class="text-xl font-playfair mb-2 decoration-1 underline underline-offset-4 decoration-gray-500">
              {{ client.name }}
            </h3>
            <p class="text-gray-400 font-lato leading-relaxed max-w-md">
              "{{ client.quote }}"
            </p>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
const clients = [
  {
    name: 'Buckeroo and Partners',
    quote: "Testimonials are short quotes from people who love your brand. It's a great way to convince customers to try your services."
  },
  {
    name: 'Stipple Unlimited',
    quote: "Testimonials are short quotes from people who love your brand. It's a great way to convince customers to try your services."
  },
  {
    name: 'Salem Court Industries',
    quote: "Testimonials are short quotes from people who love your brand. It's a great way to convince customers to try your services."
  }
]
</script>

<style scoped>
.animate-spin-slow {
  animation: spin 12s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
</style>
