<template>
  <section class="py-20 md:py-32 bg-beige text-dark-navy">
    <div class="container mx-auto px-6">
      
      <!-- Header -->
      <div 
        class="text-center mb-16 relative"
        v-motion-slide-visible-bottom
      >
        <div class="flex items-center justify-center gap-4">
           <svg class="w-8 h-8 text-dark-navy" viewBox="0 0 24 24" fill="currentColor">
             <path d="M12 0L14.59 9.41L24 12L14.59 14.59L12 24L9.41 14.59L0 12L9.41 9.41L12 0Z" />
           </svg>
           <h2 class="text-4xl md:text-5xl font-playfair">Services Offered</h2>
           <svg class="w-8 h-8 text-dark-navy" viewBox="0 0 24 24" fill="currentColor">
             <path d="M12 0L14.59 9.41L24 12L14.59 14.59L12 24L9.41 14.59L0 12L9.41 9.41L12 0Z" />
           </svg>
        </div>
      </div>

      <!-- Services Grid -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-12 text-center">
        <div 
          v-for="(service, index) in services" 
          :key="index"
          class="flex flex-col items-center group"
          v-motion-slide-visible-bottom
          :delay="index * 200"
        >
          <!-- Image Container (Oval) -->
          <div class="w-full max-w-xs aspect-[4/3] overflow-hidden rounded-[50%] mb-8 border border-dark-navy/10">
            <img 
              :src="service.image" 
              :alt="service.title" 
              class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-500 ease-out transform group-hover:scale-110"
            />
          </div>

          <h3 class="text-2xl font-playfair mb-4 max-w-[200px]">
            {{ service.title }}
          </h3>

          <p class="text-sm font-lato leading-relaxed mb-8 max-w-xs mx-auto text-gray-600">
            {{ service.description }}
          </p>

          <button class="px-8 py-3 border border-dark-navy text-xs tracking-widest hover:bg-dark-navy hover:text-white transition-colors duration-300 uppercase">
            Learn More
          </button>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
const services = [
  {
    title: 'Horizon Scanning and Foresight',
    description: 'Looking ahead and using the power of foresight for future-readiness',
    image: 'https://images.unsplash.com/photo-1551836022-d5d88e9218df?q=80&w=2070&auto=format&fit=crop' // Meeting/Group
  },
  {
    title: 'Strategic Insight and Innovation',
    description: 'Analyzing data to create a sustainable way forward',
    image: 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?q=80&w=2070&auto=format&fit=crop' // Laptop/Planning
  },
  {
    title: 'Participatory Planning',
    description: 'Collaborating with stakeholders for better impact',
    image: 'https://images.unsplash.com/photo-1531482615713-2afd69097998?q=80&w=2070&auto=format&fit=crop' // Team/Collab
  }
]
</script>
