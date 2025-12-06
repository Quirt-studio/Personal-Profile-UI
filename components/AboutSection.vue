<template>
  <section class="py-20 md:py-32 bg-dark-navy text-white overflow-hidden">
    <div class="container mx-auto px-6 md:px-12">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 md:gap-20 items-center">
        
        <!-- Left Column: Visuals -->
        <div 
          class="relative"
          v-motion-slide-visible-bottom
          :delay="200"
        >
          <!-- Starburst Decoration -->
          <div class="absolute -top-12 -left-12 w-24 h-24 md:w-32 md:h-32 text-white animate-spin-slow z-10">
             <svg viewBox="0 0 100 100" fill="currentColor">
               <!-- Simple starburst shape -->
               <path d="M50 0 L61 39 L100 50 L61 61 L50 100 L39 61 L0 50 L39 39 Z" />
               <!-- Adding more points for complexity if needed, but simple 4-point star for now or standard 12-point -->
               <path d="M50 10 L58 42 L90 50 L58 58 L50 90 L42 58 L10 50 L42 42 Z" transform="rotate(45 50 50)" />
             </svg>
          </div>

          <!-- Image Container with Arch Shape -->
          <div class="relative z-0">
            <div class="aspect-[3/4] w-full max-w-md mx-auto overflow-hidden rounded-t-[10rem]">
              <img 
                src="https://images.unsplash.com/photo-1580489944761-15a19d654956?q=80&w=1000&auto=format&fit=crop" 
                alt="Future Ready" 
                class="w-full h-full object-cover grayscale hover:scale-105 transition-transform duration-700 ease-out"
              />
            </div>
          </div>
        </div>

        <!-- Right Column: Text -->
        <div 
          class="flex flex-col justify-center"
          v-motion-slide-visible-bottom
          :delay="400"
        >
          <h2 class="text-5xl md:text-6xl font-playfair mb-8 leading-tight">
            Get <br />
            future-ready
          </h2>
          
          <div class="space-y-6 text-gray-300 font-lato leading-relaxed text-lg">
            <p>
              Change is on the horizon, and everyone needs to adapt to this fast-paced world. 
              With over 15 years in consultancy, I have helped businesses of all kinds thrive 
              amid change, through strategic innovation and bold vision.
            </p>
            <p>
              Work with me and get future-ready!
            </p>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>
.animate-spin-slow {
  animation: spin 10s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
</style>
