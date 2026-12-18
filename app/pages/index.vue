<script setup lang="ts">
/**
 * West Plumbing LLC - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with defensive fallback
const b = computed(() => live.value || null)

// Helpers for clean data access
const cleanStr = (val: any) => typeof val === 'string' ? val.trim() : ''
const isArr = (val: any) => Array.isArray(val) && val.length > 0

// Brand Colors Definition
const brandStyles = {
  '--brand': '#1e40af',      // Deep Navy Blue
  '--brand-dark': '#1e3a8a', // Darker Navy
  '--brand-soft': '#eff6ff', // Very Light Blue
  '--brand-ink': '#1e40af',  // Contrast text
}

// 2. SEO & Metadata
const title = computed(() => `${b.value?.title || 'West Plumbing LLC'} | Expert Plumber & HVAC in Gretna, LA`)
const description = computed(() => {
  const city = b.value?.complete_address?.city || 'Gretna'
  return `West Plumbing LLC provides professional plumbing, air conditioning, and HVAC services in ${city}. Trusted local contractors with ${b.value?.review_count || '90'}+ reviews.`
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// 3. Structured Data
const jsonLd = computed(() => ({
  '@type': 'Plumber',
  name: b.value?.title,
  address: {
    '@type': 'PostalAddress',
    streetAddress: b.value?.complete_address?.street,
    addressLocality: b.value?.complete_address?.city,
    addressRegion: b.value?.complete_address?.state,
    postalCode: b.value?.complete_address?.postal_code,
    addressCountry: b.value?.complete_address?.country
  },
  geo: {
    '@type': 'GeoCoordinates',
    latitude: b.value?.latitude,
    longitude: b.value?.longitude || b.value?.longtitude
  },
  telephone: b.value?.phone,
  url: b.value?.link,
  image: b.value?.thumbnail,
  aggregateRating: b.value?.review_rating ? {
    '@type': 'AggregateRating',
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  } : undefined
}))

useSchemaOrg([
  defineLocalBusiness(jsonLd.value)
])

definePageMeta({
  colorMode: 'light'
})

// 4. State Management
const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)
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

// 5. Computed Layout Data
const services = computed(() => {
  const cats = b.value?.categories || []
  return cats.map(c => ({
    title: c,
    description: `Professional ${c.toLowerCase()} solutions tailored for residential and commercial properties in the Gretna area.`,
    icon: c.includes('Plumber') ? 'i-lucide-pipette' : c.includes('AC') || c.includes('HVAC') ? 'i-lucide-wind' : 'i-lucide-wrench'
  }))
})

const reviews = computed(() => {
  const list = b.value?.user_reviews || []
  return list.filter(r => r.Description || r.text_original).slice(0, 6)
})

const gallery = computed(() => {
  const imgs = b.value?.images || []
  return imgs.map(i => i.image).filter(Boolean).slice(0, 8)
})

const faqs = [
  {
    label: 'What areas do you serve?',
    content: `We are based in Gretna, LA and provide onsite plumbing and HVAC services across the surrounding communities.`
  },
  {
    label: 'What types of payment do you accept?',
    content: `For your convenience, we accept several payment methods including ${b.value?.credit_cards_accepted?.join(', ') || 'major credit cards'}.`
  },
  {
    label: 'Do you offer emergency water heater replacement?',
    content: 'Yes, based on our customer feedback, we are known for prompt water heater replacements, often completing the job in just a few hours.'
  },
  {
    label: 'What are your standard operating hours?',
    content: 'We are open Monday through Friday from 8:00 AM to 4:30 PM. We are closed on Saturdays and Sundays.'
  }
]

// 6. Event Handlers
const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'N/A'}\n\nMessage:\n${form.message}`
  )
  
  // Since no email is provided in JSON, we use a clear call-to-action to use the phone
  // but implement the mailto as a fallback to their business name or placeholder
  const mailtoUrl = `mailto:?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const toggleMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMenu = () => {
  isMobileMenuOpen.value = false
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-blue-100" :style="brandStyles">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="-m-1.5 p-1.5 text-xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
            <UIcon name="i-lucide-droplets" class="text-(--brand) size-6" />
            <span>{{ b?.title || 'West Plumbing' }}</span>
          </a>
        </div>
        
        <div class="flex lg:hidden">
          <button 
            type="button" 
            class="-m-2.5 inline-flex items-center justify-center rounded-md p-2.5 text-slate-700"
            @click="toggleMenu"
            aria-controls="mobile-menu"
            :aria-expanded="isMobileMenuOpen"
          >
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>

        <div class="hidden lg:flex lg:gap-x-8">
          <a href="#services" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">Services</a>
          <a href="#about" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">Reviews</a>
          <a href="#location" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">Location</a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end">
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold"
          >
            {{ b.phone }}
          </UButton>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="lg:hidden" role="dialog" aria-modal="true">
        <div class="fixed inset-0 z-50 bg-black/20" @click="closeMenu"></div>
        <div class="fixed inset-y-0 right-0 z-50 w-full overflow-y-auto bg-white px-6 py-6 sm:max-w-sm ring-1 ring-slate-900/10">
          <div class="flex items-center justify-between">
            <span class="text-xl font-bold text-(--brand)">{{ b?.title }}</span>
            <button type="button" class="-m-2.5 rounded-md p-2.5 text-slate-700" @click="closeMenu">
              <UIcon name="i-lucide-x" class="size-6" />
            </button>
          </div>
          <div class="mt-6 flow-root">
            <div class="-my-6 divide-y divide-slate-500/10">
              <div class="space-y-2 py-6">
                <a href="#services" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50" @click="closeMenu">Services</a>
                <a href="#about" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50" @click="closeMenu">About</a>
                <a href="#reviews" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50" @click="closeMenu">Reviews</a>
                <a href="#contact" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50" @click="closeMenu">Contact</a>
              </div>
              <div class="py-6" v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="-mx-3 block rounded-lg px-3 py-2.5 text-base font-bold leading-7 text-(--brand) hover:bg-slate-50">
                  Call {{ b.phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 lg:grid lg:grid-cols-2 lg:gap-x-12 items-center">
          <div class="max-w-2xl lg:max-w-none">
            <div class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3 py-1 text-sm font-medium text-(--brand-ink) mb-6">
              <UIcon name="i-lucide-shield-check" class="size-4" />
              <span>Licensed & Insured Plumbing & HVAC</span>
            </div>
            <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl text-balance">
              Reliable Home Services for <span class="text-(--brand)">{{ b?.complete_address?.city || 'Gretna' }}</span> Families
            </h1>
            <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
              From emergency plumbing repairs to complete AC system maintenance, West Plumbing LLC provides the expert craftsmanship your home deserves. Serving Gretna and the Greater New Orleans area with integrity and transparency.
            </p>
            <div class="mt-10 flex flex-wrap items-center gap-x-6 gap-y-4">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${b.phone}`"
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white shadow-md rounded-lg px-8 py-4 font-bold"
              >
                Request a Quote
              </UButton>
              <a href="#services" class="text-sm font-bold leading-6 text-slate-900 hover:text-(--brand) flex items-center gap-1">
                Explore Services <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
            
            <!-- Trust Signals -->
            <div class="mt-12 flex items-center gap-8 border-t border-slate-100 pt-8" v-if="b?.review_rating">
              <div>
                <div class="flex items-center gap-1 text-yellow-500">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <p class="mt-1 text-sm text-slate-500"><strong>{{ b.review_rating }} / 5</strong> rating from {{ b.review_count }} customers</p>
              </div>
              <div class="h-8 w-px bg-slate-200"></div>
              <p class="text-sm text-slate-500 leading-tight">
                Trusted Local<br />Contractor
              </p>
            </div>
          </div>
          
          <div class="mt-16 lg:mt-0 relative">
            <div class="aspect-4/3 overflow-hidden rounded-2xl shadow-2xl ring-1 ring-slate-200">
              <img 
                :src="b?.thumbnail || 'https://images.unsplash.com/photo-1581578731522-5404286c2796?q=80&w=1200&auto=format&fit=crop'"
                alt="Plumbing professional working" 
                class="h-full w-full object-cover"
                referrerpolicy="no-referrer"
                loading="eager"
                fetchpriority="high"
                decoding="async"
              />
            </div>
            <!-- Floating highlight -->
            <div class="absolute -bottom-6 -left-6 hidden sm:block rounded-xl bg-white p-4 shadow-xl ring-1 ring-slate-100">
              <div class="flex items-center gap-3">
                <div class="flex size-10 items-center justify-center rounded-full bg-green-100 text-green-600">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <div>
                  <p class="text-sm font-bold text-slate-900">Swift Response</p>
                  <p class="text-xs text-slate-500">Water heater specialists</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Stats Bar -->
      <section class="bg-slate-50 border-y border-slate-100 py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-y-8 gap-x-4 md:grid-cols-4 lg:gap-x-12 text-center">
            <div v-for="attr in b?.about?.flatMap(a => a.options).filter(o => o.enabled).slice(0, 4)" :key="attr.name">
              <dt class="text-sm font-medium text-slate-500">{{ attr.name }}</dt>
              <dd class="mt-1 text-lg font-bold text-slate-900">Available</dd>
            </div>
            <div v-if="b?.complete_address?.city">
              <dt class="text-sm font-medium text-slate-500">Service Area</dt>
              <dd class="mt-1 text-lg font-bold text-slate-900">{{ b.complete_address.city }} & Nearby</dd>
            </div>
            <div v-if="b?.credit_cards_accepted">
              <dt class="text-sm font-medium text-slate-500">Payments</dt>
              <dd class="mt-1 text-lg font-bold text-slate-900">Cards Accepted</dd>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 sm:py-32 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-base font-bold uppercase tracking-wider text-(--brand)">About West Plumbing LLC</h2>
              <p class="mt-4 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Your Partner for Quality Home Maintenance</p>
              <div class="mt-6 space-y-6 text-lg leading-8 text-slate-600">
                <p>
                  Located in the heart of Gretna, West Plumbing LLC is more than just a plumbing company. We are a multi-skilled team of contractors dedicated to keeping your home's vital systems running smoothly. Whether it's a pipe repair, an AC overhaul, or a custom bathroom update, we bring technical precision to every job.
                </p>
                <p>
                  Our reputation is built on transparency and communication. We take the time to document our work, show you the issues through detailed photos, and explain every repair before we begin. This commitment to honesty is why Gretna homeowners continue to trust us with their most valuable asset—their home.
                </p>
              </div>
              <ul class="mt-10 grid grid-cols-1 gap-4 sm:grid-cols-2">
                <li v-for="item in ['Emergency Repairs', 'HVAC Installations', 'Water Heater Specialist', 'Licensed & Insured']" :key="item" class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="text-green-500 size-5 shrink-0" />
                  {{ item }}
                </li>
              </ul>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <img 
                v-for="(img, idx) in gallery.slice(0, 4)" 
                :key="idx"
                :src="img" 
                class="rounded-xl shadow-lg aspect-square object-cover" 
                :class="idx % 2 !== 0 ? 'mt-8' : ''"
                alt="West Plumbing job site"
              />
              <!-- Fallback if no images -->
              <img v-if="gallery.length === 0" src="https://images.unsplash.com/photo-1504148455328-c376907d081c?q=80&w=800&auto=format&fit=crop" class="rounded-xl shadow-lg aspect-square object-cover" alt="Plumbing tools" />
              <img v-if="gallery.length === 0" src="https://images.unsplash.com/photo-1621905251918-48416bd8575a?q=80&w=800&auto=format&fit=crop" class="rounded-xl shadow-lg aspect-square object-cover mt-8" alt="AC unit" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="bg-slate-50 py-24 sm:py-32 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-base font-bold uppercase tracking-wider text-(--brand)">Comprehensive Services</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Expert Care for Every System</p>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">
              We specialize in multiple trade categories to provide a single point of contact for your essential home repairs.
            </p>
          </div>
          
          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="group relative bg-white p-8 rounded-2xl shadow-sm ring-1 ring-slate-100 hover:shadow-md transition-shadow"
            >
              <div class="flex size-12 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Value Proposition -->
      <section class="py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="rounded-3xl bg-(--brand) px-8 py-16 sm:px-16 sm:py-24 lg:flex lg:items-center lg:gap-x-20">
            <div class="lg:flex-auto">
              <h2 class="text-3xl font-bold tracking-tight text-white sm:text-4xl">Why Gretna Trusts West Plumbing</h2>
              <p class="mt-6 text-lg leading-8 text-blue-100">
                Our customers consistently highlight our attention to detail, evening availability, and clean workspaces. We don't just fix the problem—we respect your home.
              </p>
              <div class="mt-10 grid grid-cols-1 gap-6 sm:grid-cols-2 text-white">
                <div class="flex items-start gap-4">
                  <UIcon name="i-lucide-camera" class="size-6 text-blue-300 shrink-0" />
                  <div>
                    <p class="font-bold">Visual Documentation</p>
                    <p class="text-sm text-blue-100">We show you photos of the issue so you understand exactly what's being fixed.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <UIcon name="i-lucide-sparkles" class="size-6 text-blue-300 shrink-0" />
                  <div>
                    <p class="font-bold">Exceptional Cleanliness</p>
                    <p class="text-sm text-blue-100">Our crews clean up thoroughly after every job—no mess left behind.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="mt-16 lg:mt-0 lg:shrink-0">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${b.phone}`"
                size="xl" 
                class="bg-white text-(--brand) hover:bg-blue-50 font-black px-10 py-5 rounded-xl shadow-xl"
              >
                Call Today
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 sm:py-32 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-base font-bold uppercase tracking-wider text-(--brand)">Selected Reviews</h2>
              <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">What Your Neighbors Are Saying</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 px-6 py-3 rounded-2xl border border-slate-100">
              <div class="text-3xl font-black text-slate-900">{{ b?.review_rating }}</div>
              <div>
                <div class="flex text-yellow-500">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b?.review_rating || 0) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
                </div>
                <div class="text-sm text-slate-500">{{ b?.review_count }} Total Reviews</div>
              </div>
            </div>
          </div>
          
          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-slate-100" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-yellow-500 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-3 fill-current" />
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed flex-grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div v-if="review.Images?.length" class="mt-4 flex gap-2 overflow-hidden">
                <img v-for="(img, i) in review.Images.slice(0, 2)" :key="i" :src="img" class="size-12 rounded-lg object-cover" alt="Review photo" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="gallery.length >= 3" class="py-24 bg-slate-900 text-white overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 mb-12">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl text-center">Our Work in Action</h2>
        </div>
        <div class="flex gap-4 overflow-x-auto pb-8 px-4 no-scrollbar">
          <div v-for="(img, idx) in gallery" :key="idx" class="shrink-0 w-72 sm:w-96 h-64 rounded-2xl overflow-hidden shadow-2xl">
            <img :src="img" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" alt="Plumbing/HVAC work gallery" />
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="location" class="py-24 sm:py-32 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Hours Column -->
            <div>
              <h2 class="text-2xl font-bold text-slate-900 mb-8">Business Hours</h2>
              <div class="space-y-4">
                <div 
                  v-for="(ranges, day) in b?.open_hours" 
                  :key="day"
                  class="flex items-center justify-between py-3 border-b border-slate-50"
                  :class="today === day ? 'bg-(--brand-soft) -mx-4 px-4 rounded-lg font-bold' : ''"
                >
                  <span class="text-slate-700">{{ day }}</span>
                  <div class="text-right">
                    <span v-if="ranges?.[0] === 'Closed'" class="text-slate-400">Closed</span>
                    <span v-else class="text-slate-900">{{ ranges?.[0] }}</span>
                    <div v-if="today === day" class="text-[10px] uppercase tracking-widest text-(--brand) font-black">Today</div>
                  </div>
                </div>
              </div>
              
              <div class="mt-12 bg-slate-50 p-8 rounded-2xl border border-slate-100">
                <h3 class="font-bold text-slate-900 flex items-center gap-2 mb-4">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand) size-5" />
                  Service Location
                </h3>
                <p class="text-slate-600 mb-6 leading-relaxed">
                  {{ b?.address }}<br />
                  {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}
                </p>
                <div class="flex flex-wrap gap-4">
                  <UButton 
                    v-if="b?.address"
                    :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
                    target="_blank"
                    color="white"
                    class="font-bold border-slate-200"
                  >
                    Get Directions
                  </UButton>
                  <UButton 
                    v-if="b?.phone"
                    :to="`tel:${b.phone}`"
                    variant="ghost"
                    class="text-(--brand) font-bold"
                  >
                    Call Office
                  </UButton>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div class="h-[400px] lg:h-auto min-h-[400px] rounded-3xl overflow-hidden shadow-inner bg-slate-100 relative ring-1 ring-slate-200">
              <iframe
                v-if="b?.address"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}`"
              ></iframe>
              <div v-else class="flex items-center justify-center h-full text-slate-400">
                Map Unavailable
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">Frequently Asked Questions</h2>
          </div>
          <UAccordion :items="faqs" color="white" variant="outline" size="xl" class="bg-white rounded-xl shadow-sm" />
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 sm:py-32 bg-white scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get in Touch</h2>
              <p class="mt-4 text-lg text-slate-600">
                Ready to schedule a repair or installation? Fill out the form or give us a call directly. We're here to help Gretna homeowners with any plumbing or HVAC challenge.
              </p>
              
              <div class="mt-12 space-y-8">
                <div v-if="b?.phone" class="flex gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Call Us</h3>
                    <p class="text-slate-600">Speak directly with our team during business hours.</p>
                    <a :href="`tel:${b.phone}`" class="mt-1 block text-xl font-bold text-(--brand) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>
                
                <div class="flex gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Our Office</h3>
                    <p class="text-slate-600">{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-100 shadow-sm">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formStatus === 'success'" class="bg-green-50 text-green-700 p-6 rounded-xl border border-green-100" role="alert">
                  <p class="font-bold flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                    Success!
                  </p>
                  <p class="mt-1 text-sm">Your email application should have opened. If it did not, please call us directly at <strong>{{ b?.phone }}</strong>.</p>
                </div>

                <div v-else class="grid gap-6">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Your Name</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all shadow-xs"
                      placeholder="Jane Doe"
                    />
                  </div>
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all shadow-xs"
                        placeholder="jane@example.com"
                      />
                    </div>
                    <div>
                      <label for="tel" class="block text-sm font-bold text-slate-700 mb-2">Phone (Optional)</label>
                      <input 
                        id="tel" 
                        v-model="form.phone" 
                        type="tel" 
                        maxlength="30"
                        class="w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all shadow-xs"
                        placeholder="(504) 000-0000"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Message</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full rounded-xl border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all shadow-xs resize-none"
                      placeholder="Tell us about your project..."
                    ></textarea>
                  </div>

                  <p class="text-xs text-slate-400">
                    * This form opens your email app with your message ready to send.
                  </p>

                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg hover:shadow-xl active:scale-95 transition-all disabled:opacity-50 disabled:cursor-not-allowed"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email...' : 'Send Message' }}
                  </button>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 pt-16 pb-8">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4 mb-16">
          <div class="col-span-full lg:col-span-1">
            <a href="#" class="text-xl font-bold text-white flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-droplets" class="text-blue-400 size-6" />
              {{ b?.title }}
            </a>
            <p class="text-sm leading-relaxed max-w-xs text-pretty">
              Gretna's trusted choice for plumbing, HVAC, and home contracting services. Quality work, honest prices, and a team that cares.
            </p>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Our Location</a></li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Services</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="cat in b?.categories?.slice(0, 4)" :key="cat" class="text-slate-400">{{ cat }}</li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-blue-400" />
                {{ b?.phone }}
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-4 text-blue-400" />
                M-F: 8 AM - 4:30 PM
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 text-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="b?.phone" class="fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 px-4 py-3 md:hidden flex gap-3 shadow-[0_-8px_30px_rgb(0,0,0,0.08)] pb-[env(safe-area-inset-bottom)]">
      <UButton 
        :to="`tel:${b.phone}`"
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-12 flex justify-center items-center gap-2 rounded-xl"
      >
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </UButton>
      <UButton 
        v-if="b?.address"
        :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
        target="_blank"
        color="white"
        class="flex-1 border-slate-200 font-bold h-12 flex justify-center items-center gap-2 rounded-xl"
      >
        <UIcon name="i-lucide-map" class="size-5" />
        Directions
      </UButton>
    </div>

  </div>
</template>

<style>
/* Utilities for smooth visuals */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Custom transitions */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Accessible hidden element */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
</style>
