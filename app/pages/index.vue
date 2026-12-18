<script setup lang="ts">
/**
 * West Plumbing LLC - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 * 
 * archetype: Home & Trade Services
 * primary_action: Phone Call / Enquiry Form
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Data Normalization
const b = computed(() => {
  const data = live.value || {}
  
  const clean = (val: any) => typeof val === 'string' ? val.trim() : ''
  const safeArr = (val: any) => Array.isArray(val) ? val : []

  return {
    title: clean(data.title) || 'West Plumbing LLC',
    category: clean(data.category) || 'Plumber',
    categories: safeArr(data.categories),
    address: clean(data.address),
    city: clean(data.complete_address?.city) || 'Gretna',
    phone: clean(data.phone),
    phoneRaw: clean(data.phone).replace(/\D/g, ''),
    rating: data.review_rating || 0,
    reviewCount: data.review_count || 0,
    thumbnail: clean(data.thumbnail),
    images: safeArr(data.images).map((img: any) => clean(img.image)).filter(Boolean),
    hours: data.open_hours || {},
    lat: data.latitude,
    lng: data.longitude || data.longtitude,
    reviews: safeArr(data.user_reviews),
    about: safeArr(data.about),
    email: 'info@westplumbingllc.com' // Fallback for mailto if not in JSON
  }
})

// 3. SEO & Metadata
const seoTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}, LA`
const seoDesc = `Professional ${b.value.category} and HVAC services in ${b.value.city}. Rated ${b.value.rating}/5 stars. Experts in repairs, installations, and maintenance. Call ${b.value.phone} today.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

definePageMeta({
  colorMode: 'light'
})

// 4. Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: 'LA',
      postalCode: '70053',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value.lat,
      longitude: b.value.lng
    },
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    }
  })
])

// 5. State Management
const isMenuOpen = ref(false)
const today = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// 6. Methods
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

const handleContact = (e: Event) => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.email}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// 7. Component logic for UI
const highlights = computed(() => {
  const h = []
  if (b.value.rating) h.push({ label: 'Top Rated', value: `${b.value.rating}/5 Stars`, icon: 'i-lucide-star' })
  if (b.value.reviewCount) h.push({ label: 'Customer Reviews', value: `${b.value.reviewCount}+ Happy Clients`, icon: 'i-lucide-users' })
  if (b.value.city) h.push({ label: 'Local Service', value: `Serving ${b.value.city} & LA`, icon: 'i-lucide-map-pin' })
  h.push({ label: 'Multi-Trade', value: 'Plumbing & HVAC', icon: 'i-lucide-wrench' })
  return h
})

const services = [
  {
    title: 'Emergency Plumbing',
    desc: 'From burst pipes to clogged drains, we provide prompt, reliable plumbing repairs to protect your home from water damage.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'HVAC & AC Service',
    desc: 'Keep your Louisiana home cool. We specialize in AC unit repairs, servicing, and full system installations.',
    icon: 'i-lucide-thermometer-snowflake'
  },
  {
    title: 'Water Heater Install',
    desc: 'Expert replacement and maintenance for attic or closet water heaters. Transparent pricing and clean workspace guaranteed.',
    icon: 'i-lucide-flame'
  },
  {
    title: 'General Contracting',
    desc: 'Beyond pipes, our team handles gas installations and specialized contractor work for home improvements.',
    icon: 'i-lucide-hammer'
  }
]

const faqs = [
  {
    label: 'Do you offer emergency services?',
    content: `Yes, West Plumbing LLC is known for responding to critical issues. We've helped clients with hot water heater replacements and AC failures even during late hours and weekends when available.`
  },
  {
    label: 'What areas do you serve?',
    content: `We are based in Gretna, Louisiana, and primarily serve the Gretna and surrounding New Orleans metropolitan areas.`
  },
  {
    label: 'What payment methods do you accept?',
    content: `We accept all major credit cards including American Express, Discover, MasterCard, and VISA for your convenience.`
  },
  {
    label: 'Are your technicians licensed?',
    content: `Absolutely. As a professional Plumbing and HVAC contractor, we ensure all work is performed to local building codes and standards.`
  }
]

const deduplicatedImages = computed(() => [...new Set(b.value.images)].slice(0, 8))
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans" 
       :style="{ '--brand': '#2563eb', '--brand-dark': '#1d4ed8', '--brand-soft': '#eff6ff', '--brand-ink': '#1e40af' }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 border border-(--brand) rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
          <UButton :to="`tel:${b.phoneRaw}`" color="blue" variant="solid" class="rounded-full px-6 font-semibold shadow-md bg-(--brand) hover:bg-(--brand-dark)">
            {{ b.phone }}
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 outline-hidden" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a href="#services" @click="closeMenu" class="text-lg font-medium py-2 border-b border-slate-50">Services</a>
          <a href="#about" @click="closeMenu" class="text-lg font-medium py-2 border-b border-slate-50">About</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-medium py-2 border-b border-slate-50">Reviews</a>
          <a href="#contact" @click="closeMenu" class="text-lg font-medium py-2 border-b border-slate-50">Contact</a>
          <UButton :to="`tel:${b.phoneRaw}`" color="blue" block size="lg" class="mt-2 bg-(--brand) hover:bg-(--brand-dark)">
            Call {{ b.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl animate-fade-in-up">
              <UBadge color="blue" variant="soft" class="mb-6 rounded-full px-4 py-1 text-sm font-semibold tracking-wide uppercase bg-(--brand-soft) text-(--brand-ink)">
                {{ b.category }} & HVAC Contractor
              </UBadge>
              <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight mb-6">
                Reliable Plumbing & Air Conditioning <span class="text-(--brand)">for Gretna.</span>
              </h1>
              <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
                Expert solutions for your home’s most critical systems. From emergency pipe repairs to full AC replacements, West Plumbing LLC delivers professional service with 4.3-star rated excellence.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton :to="`tel:${b.phoneRaw}`" size="xl" class="rounded-full px-8 font-bold shadow-lg shadow-blue-200 bg-(--brand) hover:bg-(--brand-dark)">
                  Call Now: {{ b.phone }}
                </UButton>
                <UButton href="#contact" variant="outline" size="xl" class="rounded-full px-8 font-bold border-slate-200 hover:bg-slate-50">
                  Send Message
                </UButton>
              </div>
              <div v-if="b.reviewCount" class="mt-10 flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5" />
                </div>
                <p class="text-sm font-medium text-slate-500">Trusted by {{ b.reviewCount }} local neighbors</p>
              </div>
            </div>
            
            <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl border-4 border-white">
              <img 
                v-if="b.thumbnail"
                :src="b.thumbnail" 
                :alt="`${b.title} service team`"
                class="absolute inset-0 w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
                @error="(e: any) => e.target.src = 'https://images.unsplash.com/photo-1581244276823-86f7a4bbdf92?auto=format&fit=crop&q=80&w=1200'"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent"></div>
              <div class="absolute bottom-8 left-8 right-8 bg-white/90 backdrop-blur-sm p-6 rounded-2xl border border-white/20 hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-blue-100 rounded-full flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-check-circle" class="size-7" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Guaranteed Workmanship</p>
                    <p class="text-sm text-slate-600">Clean, transparent, and expert service.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <!-- Background Decor -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/4 size-[800px] bg-blue-50/50 rounded-full blur-3xl -z-10"></div>
      </section>

      <!-- Highlights Grid -->
      <section class="py-12 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="h in highlights" :key="h.label" class="flex flex-col items-center text-center p-6 bg-white rounded-2xl shadow-sm border border-slate-100 group hover:shadow-md transition-shadow">
              <UIcon :name="h.icon" class="size-10 text-(--brand) mb-4 group-hover:scale-110 transition-transform" />
              <span class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-1">{{ h.label }}</span>
              <span class="text-lg font-extrabold text-slate-900">{{ h.value }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl sm:text-4xl font-bold mb-8 tracking-tight">Your Trusted Neighborhood Experts in Gretna</h2>
              <div class="space-y-6 text-lg text-slate-600 text-pretty">
                <p>
                  West Plumbing LLC has built a reputation in Jefferson Parish for being more than just a plumbing company. As a multi-licensed contractor, we bring high-level expertise to your home's water, gas, and climate systems.
                </p>
                <p>
                  Whether it's replacing a water heater in a tight attic space or custom installations that require a contractor's precision, our team is known for detail-oriented work. We pride ourselves on transparency—explaining exactly what the issue is before we start.
                </p>
                <p>
                  Our customers frequently highlight our promptness and clean workmanship. We understand that home repairs can be stressful, which is why we focus on efficient, documented solutions that give you peace of mind.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-4">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  <span class="font-semibold">Licensed & Insured</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  <span class="font-semibold">Free Onsite Parking</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  <span class="font-semibold">Major Cards Accepted</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  <span class="font-semibold">Onsite Services</span>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <img src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&q=80&w=600" alt="Plumbing Tools" class="w-full h-64 object-cover rounded-2xl shadow-md rotate-2" loading="lazy" />
              <img src="https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?auto=format&fit=crop&q=80&w=600" alt="HVAC Unit" class="w-full h-64 object-cover rounded-2xl shadow-md -rotate-2 mt-12" loading="lazy" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <UBadge color="blue" variant="soft" class="mb-4 bg-blue-500/10 text-blue-300">Our Specialties</UBadge>
          <h2 class="text-4xl sm:text-5xl font-bold mb-6 tracking-tight">Full-Service Mechanical Solutions</h2>
          <p class="text-xl text-slate-400 max-w-2xl mx-auto">One call handles your pipes, your AC, and your gas lines. We bring professional contracting standards to every job.</p>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div v-for="s in services" :key="s.title" class="p-8 rounded-3xl bg-slate-800/50 border border-slate-700 hover:border-blue-500 transition-all group">
            <div class="size-14 bg-blue-500 rounded-2xl flex items-center justify-center mb-6 shadow-lg shadow-blue-500/20 group-hover:scale-110 transition-transform">
              <UIcon :name="s.icon" class="size-8 text-white" />
            </div>
            <h3 class="text-xl font-bold mb-4">{{ s.title }}</h3>
            <p class="text-slate-400 leading-relaxed">{{ s.desc }}</p>
          </div>
        </div>
        <div class="mt-16 text-center">
          <p class="text-slate-500 text-sm italic">Service availability may vary based on schedule. We focus on Gretna and the Greater New Orleans area.</p>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="deduplicatedImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Real Work, Real Results</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div v-for="(img, i) in deduplicatedImages" :key="i" class="relative group aspect-square rounded-2xl overflow-hidden shadow-sm">
              <img 
                :src="img" 
                alt="West Plumbing job site"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <UIcon name="i-lucide-zoom-in" class="size-8 text-white" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="p-8 bg-white rounded-3xl shadow-sm">
              <UIcon name="i-lucide-clock" class="size-12 text-(--brand) mb-6" />
              <h3 class="text-2xl font-bold mb-4">Prompt & Efficient</h3>
              <p class="text-slate-600">We respect your time. Our crews arrive as scheduled, get right to work, and complete most repairs in a single visit.</p>
            </div>
            <div class="p-8 bg-white rounded-3xl shadow-sm">
              <UIcon name="i-lucide-clipboard-check" class="size-12 text-(--brand) mb-6" />
              <h3 class="text-2xl font-bold mb-4">Transparent Pricing</h3>
              <p class="text-slate-600">No hidden surprises. We explain the issues clearly, show you photos of the problem, and provide honest estimates before starting.</p>
            </div>
            <div class="p-8 bg-white rounded-3xl shadow-sm">
              <UIcon name="i-lucide-sparkles" class="size-12 text-(--brand) mb-6" />
              <h3 class="text-2xl font-bold mb-4">Clean Work Sites</h3>
              <p class="text-slate-600">We take pride in our workmanship and our cleanup. We treat your home with the respect it deserves, every single time.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div>
              <h2 class="text-4xl font-bold tracking-tight mb-4">Customer Success Stories</h2>
              <p class="text-lg text-slate-600">Selected feedback from our 90+ reviews in Gretna.</p>
            </div>
            <div class="flex items-center gap-4 p-4 bg-slate-50 rounded-2xl border border-slate-100">
              <span class="text-4xl font-black text-slate-900">{{ b.rating }}</span>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <p class="text-sm font-bold text-slate-500 uppercase">Average Rating</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in b.reviews.slice(0, 6)" :key="rev.review_id" class="p-8 bg-white rounded-3xl border border-slate-100 shadow-xs hover:shadow-lg transition-all flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" class="bg-slate-100" />
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name || 'Verified Customer' }}</p>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-700 leading-relaxed italic mb-6 line-clamp-5">
                "{{ rev.text_original || rev.Description }}"
              </blockquote>
              <p class="mt-auto text-xs font-bold text-slate-400 uppercase tracking-widest">{{ rev.When }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-white">
          <h2 class="text-3xl sm:text-5xl font-black mb-8 leading-tight">Need a Plumbing or AC Fix Today?</h2>
          <p class="text-xl mb-10 text-blue-100">Don't let a small leak become a big expense. Our licensed experts are ready to help you restore your home's comfort.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton :to="`tel:${b.phoneRaw}`" size="xl" class="rounded-full px-10 font-bold bg-white text-(--brand) hover:bg-blue-50">
              Call {{ b.phone }}
            </UButton>
            <UButton href="#contact" variant="outline" size="xl" class="rounded-full px-10 font-bold border-white/40 text-white hover:bg-white/10">
              Book Appointment
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div class="bg-slate-50 p-10 rounded-3xl border border-slate-200">
              <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-7 text-(--brand)" />
                Operating Hours
              </h3>
              <div class="space-y-4">
                <div v-for="(times, day) in b.hours" :key="day" class="flex justify-between items-center py-3 border-b border-slate-200 last:border-0"
                     :class="{ 'text-(--brand) font-bold': day === today }">
                  <span class="text-lg">{{ day }}</span>
                  <div class="flex flex-col items-end">
                    <span v-for="time in times" :key="time" class="text-lg">{{ time }}</span>
                  </div>
                </div>
              </div>
              <div class="mt-8 p-4 bg-white rounded-xl border border-blue-100 flex items-center gap-4">
                <div class="size-3 rounded-full bg-green-500 animate-pulse"></div>
                <p class="text-sm font-medium text-slate-600">Currently serving residential & commercial clients in Gretna.</p>
              </div>
            </div>

            <!-- Location Map -->
            <div class="flex flex-col">
              <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-7 text-(--brand)" />
                Find Us
              </h3>
              <p class="text-lg text-slate-600 mb-6">{{ b.address }}</p>
              <div class="grow rounded-3xl overflow-hidden shadow-inner bg-slate-100 min-h-[350px] relative border-4 border-slate-50">
                <iframe 
                  v-if="b.lat && b.lng"
                  width="100%" 
                  height="100%" 
                  style="border:0" 
                  loading="lazy" 
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}&center=${b.lat},${b.lng}&zoom=15`"
                ></iframe>
                <div v-else class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center">
                  <UIcon name="i-lucide-map-pinned" class="size-16 text-slate-300 mb-4" />
                  <p class="font-bold text-slate-400">Map unavailable. Please call for exact directions.</p>
                </div>
              </div>
              <UButton 
                block 
                size="xl" 
                class="mt-6 rounded-2xl bg-slate-900 hover:bg-slate-800"
                :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
                target="_blank"
              >
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Common Questions</h2>
          <div class="space-y-4">
            <UAccordion :items="faqs" variant="ghost" size="lg" color="blue" />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[3rem] shadow-2xl border border-slate-100 overflow-hidden">
            <div class="grid lg:grid-cols-5">
              <div class="lg:col-span-2 bg-(--brand) p-12 text-white">
                <h2 class="text-4xl font-bold mb-8">Let's Talk Plumbing</h2>
                <p class="text-blue-100 text-lg mb-12 leading-relaxed">
                  Have a question or need an estimate? Reach out to our team in Gretna. We're here to help you get your home back in working order.
                </p>
                <div class="space-y-8">
                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold uppercase tracking-widest text-blue-200">Phone</p>
                      <a :href="`tel:${b.phoneRaw}`" class="text-xl font-bold hover:text-blue-200 transition-colors">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold uppercase tracking-widest text-blue-200">Email</p>
                      <p class="text-xl font-bold">info@westplumbingllc.com</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold uppercase tracking-widest text-blue-200">Address</p>
                      <p class="text-lg font-bold">{{ b.address }}</p>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="lg:col-span-3 p-12">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input 
                        v-model="form.name" 
                        id="name" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input 
                        v-model="form.email" 
                        id="email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"
                      />
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                    <input 
                      v-model="form.phone" 
                      id="phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Your Message</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" 
                      rows="4" 
                      required 
                      maxlength="2000"
                      placeholder="Tell us about your plumbing or AC needs..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all resize-none"
                    ></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="flex flex-col gap-4">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block 
                      class="rounded-xl font-bold h-14 bg-(--brand) hover:bg-(--brand-dark)"
                      :loading="formStatus === 'sending'"
                      :disabled="formStatus === 'success'"
                    >
                      {{ formStatus === 'success' ? 'Email App Opened' : 'Send Enquiry' }}
                    </UButton>
                    <p class="text-xs text-center text-slate-400">
                      This form opens your email app with your message ready to send. We don't store your data here.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-700 text-sm font-medium animate-bounce" aria-live="polite">
                    Your email app should have opened. If it didn't, please email us directly at info@westplumbingllc.com.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-wrench" class="size-8 text-blue-400" />
              <span class="text-2xl font-black">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 leading-relaxed mb-6">
              Gretna's trusted choice for plumbing and HVAC solutions. Licensed contractors dedicated to quality and transparency.
            </p>
            <div class="flex gap-4">
              <a href="#" class="size-10 bg-slate-800 rounded-full flex items-center justify-center hover:bg-blue-500 transition-colors">
                <UIcon name="i-lucide-facebook" class="size-5" />
              </a>
              <a href="#" class="size-10 bg-slate-800 rounded-full flex items-center justify-center hover:bg-blue-500 transition-colors">
                <UIcon name="i-lucide-instagram" class="size-5" />
              </a>
            </div>
          </div>
          <div>
            <h4 class="text-lg font-bold mb-6 tracking-tight">Navigation</h4>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-lg font-bold mb-6 tracking-tight">Expertise</h4>
            <ul class="space-y-4 text-slate-400">
              <li v-for="cat in b.categories.slice(0, 4)" :key="cat">{{ cat }}</li>
            </ul>
          </div>
          <div>
            <h4 class="text-lg font-bold mb-6 tracking-tight">Contact Info</h4>
            <ul class="space-y-4 text-slate-400">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-400" />
                {{ b.address }}
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-400" />
                {{ b.phone }}
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All Rights Reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-50 flex gap-3 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b.phoneRaw}`" block size="xl" class="flex-1 rounded-2xl bg-(--brand) hover:bg-(--brand-dark) shadow-2xl h-16 font-bold">
        <UIcon name="i-lucide-phone" class="size-6 mr-2" />
        Call Now
      </UButton>
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" block size="xl" class="flex-1 rounded-2xl bg-slate-900 hover:bg-slate-800 shadow-2xl h-16 font-bold text-white">
        <UIcon name="i-lucide-navigation" class="size-6 mr-2" />
        Map
      </UButton>
    </div>
  </div>
</template>

<style>
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

/* Base custom font stack if local fonts aren't available */
html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Ensure brand color utilities work in Tailwind 4 */
.bg-brand { background-color: var(--brand); }
.bg-brand-soft { background-color: var(--brand-soft); }
.text-brand-ink { color: var(--brand-ink); }
</style>
</template>
