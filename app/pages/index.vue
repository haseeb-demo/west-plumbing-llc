<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

// SEO
useSeoMeta({
  title: computed(() => `${b.value?.title || 'Business'} | ${b.value?.category || 'Services'} in ${b.value?.complete_address?.city || 'Gretna'}`),
  description: computed(() => b.value?.description || `Professional ${b.value?.category || 'plumbing and HVAC services'} located in ${b.value?.complete_address?.city || 'Gretna'}. Contact us today.`),
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// Data Processing
const title = computed(() => b.value?.title || 'West Plumbing LLC')
const phone = computed(() => b.value?.phone || '')
const address = computed(() => {
  const addr = b.value?.complete_address
  return addr ? `${addr.street}, ${addr.city}, ${addr.state} ${addr.postal_code}` : (b.value?.address || '')
})

const reviews = computed(() => {
  const allReviews = safeArray<any>(b.value?.user_reviews)
  return allReviews
    .filter(r => cleanString(r.text_original || r.text_translated || r.Description))
    .slice(0, 6)
})

// Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${encodeURIComponent('info@westplumbing.com')}` +
    `?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via the website')}` +
    `&body=${encodeURIComponent(form.value.message + '\n\nName: ' + form.value.name + '\nEmail: ' + form.value.email + (form.value.phone ? '\nPhone: ' + form.value.phone : ''))}`
  
  window.location.href = mailto
  status.value = 'success'
}

// Time
const isTodayOpen = ref(false)
onMounted(() => {
  const day = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: 'America/Chicago' })
  isTodayOpen.value = !!b.value?.open_hours?.[day]
})

</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <a href="#main" class="sr-only">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-stone-200 bg-white/95 backdrop-blur">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Main navigation">
        <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ title }}</span>
        <div class="hidden md:flex gap-6 items-center">
          <a href="#services" class="text-sm hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${phone}`" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        </div>
      </nav>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative bg-stone-50 py-20 px-4">
        <div class="mx-auto max-w-7xl grid md:grid-cols-2 gap-12 items-center">
          <div>
            <UBadge v-if="b?.category" variant="soft" class="mb-4">{{ b.category }}</UBadge>
            <h1 class="text-5xl font-extrabold tracking-tight mb-6">{{ title }}</h1>
            <p class="text-xl text-stone-600 mb-8 max-w-lg">Professional plumbing, HVAC, and gas installation services serving Gretna and surrounding areas.</p>
            <div class="flex gap-4">
              <UButton href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Get a Quote</UButton>
              <UButton :to="`tel:${phone}`" variant="outline" size="lg">Call: {{ phone }}</UButton>
            </div>
          </div>
          <div v-if="b?.images?.[0]?.image" class="aspect-video rounded-2xl overflow-hidden shadow-xl">
            <img :src="b.images[0].image" :alt="title" class="size-full object-cover" fetchpriority="high" />
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 px-4 border-b border-stone-100">
        <div class="mx-auto max-w-7xl grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <p class="text-3xl font-bold">{{ b?.review_rating || '4.0' }}</p>
            <p class="text-sm text-stone-500">{{ b?.review_count || 0 }} Reviews</p>
          </div>
          <div class="text-center">
            <p class="text-3xl font-bold">{{ b?.complete_address?.city || 'Gretna' }}</p>
            <p class="text-sm text-stone-500">Service Area</p>
          </div>
          <div class="text-center">
            <p class="text-3xl font-bold">{{ isTodayOpen ? 'Open' : 'Closed' }}</p>
            <p class="text-sm text-stone-500">Today</p>
          </div>
          <div class="text-center">
            <p class="text-3xl font-bold">Local</p>
            <p class="text-sm text-stone-500">Family Owned</p>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 px-4">
        <div class="mx-auto max-w-7xl">
          <h2 class="text-3xl font-bold mb-12">Our Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="cat in safeArray(b?.categories).slice(0, 6)" :key="cat" class="p-6 rounded-xl bg-(--brand-soft) border border-stone-200">
              <UIcon name="i-lucide-wrench" class="text-(--brand) size-8 mb-4" />
              <h3 class="text-lg font-semibold">{{ cat }}</h3>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 px-4 bg-stone-50">
        <div class="mx-auto max-w-5xl">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="p-6 bg-white rounded-xl shadow-xs">
              <div class="flex items-center gap-2 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <p class="text-xs text-stone-500">{{ rev.published_at?.split('T')[0] }}</p>
                </div>
              </div>
              <p class="text-stone-700 line-clamp-4">{{ rev.text_original || rev.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-4">
        <div class="mx-auto max-w-7xl grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="text-lg text-stone-600 mb-8">Need plumbing or HVAC service? Get in touch today.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ address }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="space-y-4 p-6 bg-stone-50 rounded-xl">
            <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" autocomplete="off" />
            <div>
              <label for="name" class="block text-sm font-medium">Name</label>
              <input v-model="form.name" type="text" id="name" required maxlength="100" class="w-full p-2 border border-stone-300 rounded-md" />
            </div>
            <div>
              <label for="email" class="block text-sm font-medium">Email</label>
              <input v-model="form.email" type="email" id="email" required maxlength="254" class="w-full p-2 border border-stone-300 rounded-md" />
            </div>
            <div>
              <label for="message" class="block text-sm font-medium">Message</label>
              <textarea v-model="form.message" id="message" required maxlength="2000" rows="4" class="w-full p-2 border border-stone-300 rounded-md"></textarea>
            </div>
            <UButton type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) hover:bg-(--brand-dark)">Send Message</UButton>
            <p v-if="status === 'success'" class="text-sm text-emerald-600">Your email app should have opened. If not, contact us at info@westplumbing.com</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 px-4 border-t border-stone-200 text-center text-sm text-stone-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-stone-200 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <UButton :to="`tel:${phone}`" class="flex-1 bg-(--brand) justify-center">Call Now</UButton>
      <UButton href="#contact" class="flex-1 justify-center" variant="outline">Enquiry</UButton>
    </div>
  </div>
</template>

<style scoped>
html { scroll-behavior: smooth; }
</style>
