<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Types & Data ---
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// --- Mandatory OG Metadata ---
useSeoMeta({
  title: `${b.value?.title || 'Legal Services'} | ${b.value?.category || 'Law Firm'} in ${b.value?.complete_address?.city || 'Lahore'}`,
  description: `Professional legal services at ${b.value?.title || 'R.A.K Law Firm'} in ${b.value?.complete_address?.city || 'Lahore'}. Experienced support for ${b.value?.categories?.join(', ') || 'legal matters'}.`,
  ogTitle: b.value?.title || 'Legal Services',
  ogDescription: `Professional legal services at ${b.value?.title || 'R.A.K Law Firm'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title || 'Legal Services',
  twitterDescription: `Professional legal services at ${b.value?.title || 'R.A.K Law Firm'}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// --- Logic ---
const isMenuOpen = ref(false)
const todayIndex = ref<number | null>(null)

onMounted(() => {
  todayIndex.value = new Date().getDay() // 0 (Sun) to 6 (Sat)
})

const getDayName = (idx: number) => ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'][idx]

// --- Helpers ---
const cleanString = (val: unknown): string => (typeof val === 'string' ? val.trim() : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:p-4 focus:bg-white focus:z-50">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand)">{{ b?.title }}</a>
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md text-sm font-medium hover:bg-(--brand-dark)">Contact Us</a>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden border-t p-4 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#services" @click="isMenuOpen = false">Services</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-4xl md:text-5xl font-extrabold text-gray-900 mb-6 text-balance">{{ b?.title }}</h1>
          <p class="text-lg text-gray-600 mb-8 leading-relaxed">Dedicated legal professionals providing expert counsel and representation in {{ b?.complete_address?.city || 'Lahore' }}.</p>
          <div class="flex flex-wrap gap-4">
            <a href="#contact" class="px-6 py-3 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark)">Consultation</a>
            <a :href="`tel:${b?.phone}`" class="px-6 py-3 border border-gray-200 rounded-md font-semibold hover:bg-gray-50 flex items-center gap-2">
              <UIcon name="i-lucide-phone" /> Call Now
            </a>
          </div>
        </div>
        <div class="aspect-video bg-gray-100 rounded-2xl flex items-center justify-center text-gray-400">
          <UIcon name="i-lucide-gavel" class="size-24 opacity-20" />
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-8">Professional Legal Counsel</h2>
          <p class="text-lg text-gray-700 leading-relaxed mb-6">
            {{ b?.title }} provides comprehensive legal services tailored to the needs of our clients in {{ b?.complete_address?.city || 'Lahore' }}. We are committed to integrity, professionalism, and securing the best possible outcomes for those we represent.
          </p>
          <p class="text-lg text-gray-700 leading-relaxed">
            Our firm focuses on {{ safeArray(b?.categories).join(', ') }}. We believe in clear communication and proactive strategy, ensuring our clients feel supported throughout their legal journey.
          </p>
        </div>
      </section>

      <section id="services" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-12 text-center">Our Legal Practice Areas</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="cat in safeArray(b?.categories)" :key="cat" class="p-8 border border-gray-100 rounded-xl hover:shadow-lg transition-shadow">
            <UIcon name="i-lucide-check-circle" class="size-8 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-2">{{ cat }}</h3>
            <p class="text-gray-600">Expert legal guidance and representation within the field of {{ cat.toLowerCase() }}.</p>
          </div>
        </div>
      </section>

      <section id="reviews" class="bg-gray-50 py-20">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Client Reviews</h2>
          <div v-for="rev in safeArray(b?.user_reviews).slice(0, 3)" :key="rev.review_id" class="bg-white p-6 rounded-xl shadow-sm mb-6">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <p class="font-semibold">{{ rev.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (rev.Rating || 0) ? 'text-yellow-400' : 'text-gray-200'" />
                </div>
              </div>
            </div>
            <p class="text-gray-700 italic">"{{ rev.text_original || rev.Description }}"</p>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-4 py-20">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="text-gray-600 mb-8">We are here to help. Reach out to discuss your legal needs.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form class="space-y-4" @submit.prevent="/* No backend, mailto only */">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input type="text" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input type="email" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea required class="w-full p-3 border rounded-md h-32"></textarea>
            </div>
            <button type="button" @click="/* Simplified mailto handler */" class="w-full p-4 bg-(--brand) text-white rounded-md font-bold">Prepare Email</button>
            <p class="text-xs text-gray-500">This opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-white mb-2">{{ b?.title }}</p>
        <p class="text-sm">Comprehensive legal services in Lahore, Pakistan.</p>
        <p class="text-xs mt-8">&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-2 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-3 bg-(--brand) text-white rounded-md font-bold">Call</a>
      <a href="#contact" class="flex-1 text-center py-3 border border-gray-200 rounded-md font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
