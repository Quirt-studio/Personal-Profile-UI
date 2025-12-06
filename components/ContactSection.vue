<template>
  <section id="contact" class="py-20 bg-beige text-dark-navy flex flex-col items-center">
    <!-- Title -->
    <div class="container mx-auto px-6 text-center mb-12">
      <h2 
        class="text-5xl md:text-6xl font-playfair mb-12"
        v-motion-slide-visible-bottom
      >
        Work with Me
      </h2>
      
      <!-- Image -->
      <div 
        class="w-full max-w-2xl mx-auto aspect-[16/9] overflow-hidden rounded-t-[15rem] mb-20"
        v-motion-slide-visible-bottom
        :delay="200"
      >
        <img 
          src="https://images.unsplash.com/photo-1515378791036-0648a3ef77b2?q=80&w=2070&auto=format&fit=crop" 
          alt="Work with me" 
          class="w-full h-full object-cover grayscale hover:scale-105 transition-transform duration-700"
        />
      </div>

      <!-- Contact Info / Footer -->
      <div 
        class="grid grid-cols-1 md:grid-cols-3 gap-12 md:gap-8 text-center border-t border-dark-navy/10 pt-16 w-full"
        v-motion-slide-visible-bottom
        :delay="400"
      >
        
        <!-- Phone -->
        <div class="flex flex-col items-center">
          <h3 class="font-playfair text-lg underline mb-2">Phone Number</h3>
          <p class="font-lato text-sm text-gray-600 hover:text-dark-navy transition-colors">
            <a href="tel:+11234567890">(123) 456-7890</a>
          </p>
        </div>

        <!-- Address -->
        <div class="flex flex-col items-center">
          <h3 class="font-playfair text-lg underline mb-2">Mailing Address</h3>
          <p class="font-lato text-sm text-gray-600">
            123 Anywhere St. Any City, ST 12345
          </p>
        </div>

        <!-- Email -->
        <div class="flex flex-col items-center">
          <h3 class="font-playfair text-lg underline mb-2">Email Address</h3>
          <p class="font-lato text-sm text-gray-600 hover:text-dark-navy transition-colors">
            <a href="mailto:hello@reallygreatsite.com">hello@reallygreatsite.com</a>
          </p>
        </div>

      </div>

    </div>
  </section>
</template>
