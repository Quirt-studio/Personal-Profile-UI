<template>
  <section class="relative h-screen w-full flex items-center justify-center overflow-hidden">
    <!-- Background Image -->
    <div class="absolute inset-0 z-0">
      <img 
        src="https://images.unsplash.com/photo-1531746020798-e6953c6e8e04?q=80&w=2550&auto=format&fit=crop" 
        alt="Freya Moore Portrait" 
        class="w-full h-full object-cover grayscale"
      />
      <!-- Overlay -->
      <div class="absolute inset-0 bg-black/40"></div>
    </div>

    <!-- Content -->
    <div 
      class="relative z-10 text-center text-white px-4"
      v-motion-slide-visible-bottom
      :delay="200"
      :duration="1000"
    >
      <div class="mb-6">
        <!-- Decorative Sun/Line element (Simple SVG placeholder) -->
        <svg class="w-16 h-16 mx-auto mb-4 text-white/80" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
           <path d="M12 2L12 22" />
           <path d="M2 12L22 12" />
           <path d="M4.93 4.93L19.07 19.07" />
           <path d="M19.07 4.93L4.93 19.07" />
        </svg>
      </div>
      
      <h1 class="text-5xl md:text-7xl lg:text-8xl font-playfair mb-4 tracking-wide">
        FREYA MOORE
      </h1>
      
      <p class="text-sm md:text-base lg:text-lg tracking-[0.2em] uppercase mb-12 text-white/90 font-lato">
        PR Consultancy & Coaching
      </p>
      
      <a 
        href="#contact"
        class="inline-block px-8 py-3 border border-white text-white text-xs md:text-sm tracking-widest hover:bg-white hover:text-dark-navy transition-colors duration-300 uppercase"
      >
        Book a Consultation
      </a>
    </div>
  </section>
</template>


