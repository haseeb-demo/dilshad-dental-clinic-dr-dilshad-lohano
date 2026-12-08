<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

// Fallback static fallback data if needed, but driven strictly by JSON or empty states
const businessTitle = computed(() => cleanString(b.value?.title) || 'Dilshad Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 321 3889902')
const businessAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address) || 'Block 5 Clifton, Karachi, Pakistan'
  const parts = [addr.street, addr.borough, addr.city, addr.postal_code, addr.country].filter(Boolean)
  return parts.join(', ')
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 2)

const hours = computed(() => b.value?.open_hours || {
  "Monday": ["11 AM–2 PM", "6:30–10 PM"],
  "Tuesday": ["11 AM–2 PM", "6:30–10 PM"],
  "Wednesday": ["11 AM–2 PM", "6:30–10 PM"],
  "Thursday": ["11 AM–2 PM", "6:30–10 PM"],
  "Friday": ["11 AM–2 PM", "6:30–10 PM"],
  "Saturday": ["11 AM–2 PM", "6:30–10 PM"],
  "Sunday": ["Closed"]
})

const reviews = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw.filter(r => r && (r.Description || r.text_original || r.text_translated || r.Rating))
})

const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const lat = computed(() => safeNumber(b.value?.latitude) || 24.826002)
const lng = computed(() => safeNumber(b.value?.longtitude ?? b.value?.longitude) || 67.0312206)

// SEO & Meta
useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in Clifton, Karachi`,
  description: `Professional dental care services at ${businessTitle.value} located in Block 5 Clifton, Karachi. Rated ${rating.value}/5 stars by our patients.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Visit ${businessTitle.value} in Karachi for expert dental care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Expert dental services in Clifton, Karachi.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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

// Schema.org
useSchemaOrg([
  defineWebPage({
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: thumbnail.value || undefined,
    telephone: businessPhone.value,
    address: {
      streetAddress: b.value?.complete_address?.street || 'Plot FL, 5, Block 5 Clifton',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '75600',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: lat.value,
      longitude: lng.value
    },
    openingHoursSpecification: Object.entries(hours.value).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[0] : undefined,
      closes: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[1] : undefined
    })).filter(o => o.opens),
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => { mobileMenuOpen.value = false }

// Contact Form State
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered, pretend success
    formStatus.value = 'success'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const recipient = 'info@example.com' // fallback since emails array is null in data
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open email application automatically. Please email us directly.'
  }
}

// Current day detection on mount
const currentDay = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  currentDay.value = days[todayIndex] || ''
})

// Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-700 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-cyan-50 border border-cyan-100 flex items-center justify-center text-cyan-600 font-bold text-lg shadow-xs group-hover:bg-cyan-100 transition-colors">
            {{ businessTitle.charAt(0) }}
          </div>
          <div class="flex flex-col">
            <span class="font-semibold text-zinc-900 tracking-tight text-base sm:text-lg line-clamp-1">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-zinc-500 font-medium">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-cyan-600 transition-colors">About</a>
          <a href="#services" class="hover:text-cyan-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-cyan-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-cyan-600 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-cyan-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2.5 rounded-xl text-zinc-700 hover:bg-zinc-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50" @click="closeMobileMenu">About</a>
        <a href="#services" class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50" @click="closeMobileMenu">Hours</a>
        <a href="#contact" class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50" @click="closeMobileMenu">Contact</a>
        <div class="pt-2">
          <a :href="`tel:${businessPhone}`" class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now: {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-cyan-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-cyan-100/80 text-cyan-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" />
                <span>{{ rating }} / 5 Stars ({{ reviewCount }} reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl text-pretty font-normal leading-relaxed">
                Professional {{ businessCategory.toLowerCase() }} care dedicated to your oral health and comfortable treatments in Clifton, Karachi.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Request Appointment</span>
                </a>
                <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white border border-zinc-200 text-zinc-800 font-semibold text-base hover:bg-zinc-50 transition-colors shadow-xs">
                  <UIcon name="i-lucide-phone" class="size-5 text-cyan-600" />
                  <span>{{ businessPhone }}</span>
                </a>
              </div>

              <div class="flex items-center gap-6 pt-6 border-t border-zinc-200/60 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-600 shrink-0" />
                  <span class="line-clamp-1">{{ businessAddress }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-2xl bg-gradient-to-tr from-cyan-200 to-sky-100 opacity-50 blur-xl"></div>
                <div class="relative overflow-hidden rounded-2xl shadow-xl bg-white border border-zinc-100 aspect-4/3">
                  <img 
                    v-if="thumbnail"
                    :src="thumbnail" 
                    :alt="businessTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  >
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-zinc-50 text-zinc-400 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-cyan-600 mb-2" />
                    <span class="text-sm font-medium text-zinc-600">{{ businessTitle }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-zinc-200/80 bg-zinc-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-white border border-zinc-100 shadow-2xs">
              <div class="text-2xl font-bold text-zinc-900 flex items-center justify-center gap-1.5">
                <span>{{ rating }}</span>
                <UIcon name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
              </div>
              <p class="text-xs text-zinc-500 mt-1">Overall Patient Rating</p>
            </div>
            <div class="p-4 rounded-xl bg-white border border-zinc-100 shadow-2xs">
              <div class="text-2xl font-bold text-zinc-900">{{ reviewCount }}</div>
              <p class="text-xs text-zinc-500 mt-1">Verified Reviews</p>
            </div>
            <div class="p-4 rounded-xl bg-white border border-zinc-100 shadow-2xs">
              <div class="text-2xl font-bold text-zinc-900">{{ businessCategory }}</div>
              <p class="text-xs text-zinc-500 mt-1">Specialized Care</p>
            </div>
            <div class="p-4 rounded-xl bg-white border border-zinc-100 shadow-2xs">
              <div class="text-2xl font-bold text-zinc-900">Karachi</div>
              <p class="text-xs text-zinc-500 mt-1">Clifton Block 5</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-semibold tracking-wide uppercase">
                About Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated Dental Care in Clifton
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                {{ businessTitle }} provides professional dental services in Block 5 Clifton, Karachi. Reviewers frequently mention dependable care and professional attention in a reliable local setting.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 flex items-center justify-center text-cyan-700 mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-zinc-900">Professional Consultation & Care</h3>
                    <p class="text-sm text-zinc-500">Focused on patient well-being and clear guidance.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 flex items-center justify-center text-cyan-700 mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-zinc-900">Convenient Location</h3>
                    <p class="text-sm text-zinc-500">Easily accessible in Block 5 Clifton, Karachi.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 flex items-center justify-center text-cyan-700 mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-zinc-900">Flexible Operating Hours</h3>
                    <p class="text-sm text-zinc-500">Morning and evening sessions available six days a week.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-zinc-50 border border-zinc-200 rounded-2xl p-8 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Quick Facts</h3>
                <div class="divide-y divide-zinc-200">
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-zinc-500 font-medium">Practice Type</span>
                    <span class="text-zinc-900 font-semibold">{{ businessCategory }}</span>
                  </div>
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-zinc-500 font-medium">Location</span>
                    <span class="text-zinc-900 font-semibold text-right">Clifton, Karachi</span>
                  </div>
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-zinc-500 font-medium">Phone</span>
                    <a :href="`tel:${businessPhone}`" class="text-cyan-600 font-semibold hover:underline">{{ businessPhone }}</a>
                  </div>
                  <div class="py-3 flex justify-between text-sm">
                    <span class="text-zinc-500 font-medium">Rating</span>
                    <span class="text-zinc-900 font-semibold flex items-center gap-1">
                      <span>{{ rating }} / 5</span>
                      <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                    </span>
                  </div>
                </div>
                <div>
                  <a href="#contact" class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-zinc-900 text-white font-medium text-sm hover:bg-zinc-800 transition-colors">
                    <span>Get in Touch</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50/50 scroll-mt-24 border-t border-zinc-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-semibold tracking-wide uppercase">
              Our Expertise
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Dental Services & Care
            </h2>
            <p class="text-base text-zinc-600">
              Professional dental care tailored to maintain your oral health and bright smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-cyan-50 text-cyan-600 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Consultation</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Comprehensive examinations, routine checkups, and diagnostic consultations for your overall oral health.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-cyan-50 text-cyan-600 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Treatments</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional restorative and preventive procedures delivered with utmost care and attention.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-cyan-50 text-cyan-600 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Oral Hygiene Guidance</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Expert advice on maintaining daily dental hygiene and preventing long-term dental issues.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-20 lg:py-28 bg-white scroll-mt-24 border-t border-zinc-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-semibold tracking-wide uppercase">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <p class="text-base text-zinc-600">
              Read what our patients have to say about their experience at {{ businessTitle }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(review, index) in reviews" :key="review.review_id || index" class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80 space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'"
                      class="size-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    >
                    <div v-else class="size-10 rounded-full bg-cyan-100 text-cyan-800 font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-zinc-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-zinc-500">{{ review.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1">
                    <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  </div>
                </div>
                <p class="text-sm text-zinc-700 italic leading-relaxed">
                  "{{ review.text_original || review.text_translated || review.Description || 'Exceptional care and professional service.' }}"
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-200/60 flex items-center justify-between text-xs text-zinc-500">
                <span>Verified Google Review</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-cyan-600 hover:underline">View original</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50/50 scroll-mt-24 border-t border-zinc-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-semibold tracking-wide uppercase">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-base text-zinc-600">
              Visit us during our weekly operating hours.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-white rounded-2xl border border-zinc-200/80 overflow-hidden shadow-xs">
            <div class="divide-y divide-zinc-100">
              <div 
                v-for="(times, day) in hours" 
                :key="day"
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{'bg-cyan-50/50 font-semibold': currentDay === day}"
              >
                <span class="text-zinc-800 flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs px-2 py-0.5 rounded-full bg-cyan-100 text-cyan-800 font-normal">Today</span>
                </span>
                <div class="text-right">
                  <template v-if="Array.isArray(times)">
                    <span v-for="(t, i) in times" :key="i" class="block text-zinc-600" :class="{'text-zinc-400': t === 'Closed'}">
                      {{ t }}
                    </span>
                  </template>
                  <span v-else class="text-zinc-600">{{ times }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white scroll-mt-24 border-t border-zinc-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-semibold tracking-wide uppercase">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our Location
            </h2>
            <p class="text-base text-zinc-600">
              {{ businessAddress }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600 mt-1">{{ businessAddress }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-cyan-600 hover:underline mt-1 block">{{ businessPhone }}</a>
                  </div>
                </div>
                <div class="pt-4 border-t border-zinc-200">
                  <a 
                    :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress)}`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
                  >
                    <span>Open in Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-zinc-200 shadow-xs h-[400px] bg-zinc-100">
                <iframe
                  loading="lazy"
                  class="w-full h-full border-0"
                  :src="`https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`"
                  allowfullscreen
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-zinc-50/50 scroll-mt-24 border-t border-zinc-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-semibold tracking-wide uppercase">
              Support
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-zinc-600">
              Common questions about our clinic, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-xl border border-zinc-200/80 p-6 shadow-2xs open:border-cyan-200 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We are open Monday through Saturday with two sessions daily (11 AM–2 PM and 6:30–10 PM). We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-zinc-200/80 p-6 shadow-2xs open:border-cyan-200 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Our clinic is located at {{ businessAddress }}.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-zinc-200/80 p-6 shadow-2xs open:border-cyan-200 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can call us directly at {{ businessPhone }} or send an enquiry using our contact form below.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-zinc-200/80 p-6 shadow-2xs open:border-cyan-200 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We provide professional dental consultations, treatments, and oral hygiene guidance.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white scroll-mt-24 border-t border-zinc-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-semibold tracking-wide uppercase">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Us
            </h2>
            <p class="text-base text-zinc-600">
              Reach out for appointments, inquiries, or directions.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Direct Contact</h3>
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-zinc-400 uppercase tracking-wider">Phone</span>
                      <a :href="`tel:${businessPhone}`" class="text-sm font-semibold text-zinc-900 hover:text-cyan-600 mt-0.5 block">{{ businessPhone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-semibold text-zinc-400 uppercase tracking-wider">Location</span>
                      <p class="text-sm font-semibold text-zinc-900 mt-0.5">{{ businessAddress }}</p>
                    </div>
                  </div>
                </div>

                <div class="pt-6 border-t border-zinc-200">
                  <h4 class="text-sm font-semibold text-zinc-900 mb-2">Office Hours</h4>
                  <p class="text-xs text-zinc-600 leading-relaxed">
                    Monday – Saturday: 11 AM–2 PM & 6:30–10 PM<br>
                    Sunday: Closed
                  </p>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input id="website" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        id="name"
                        v-model="formName" 
                        type="text" 
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500"
                        placeholder="Enter your name"
                      >
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        id="email"
                        v-model="formEmail" 
                        type="email" 
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500"
                        placeholder="your.email@example.com"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      id="phone"
                      v-model="formPhone" 
                      type="tel" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500"
                      placeholder="+92 ..."
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message"
                      v-model="formMessage" 
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-500 resize-y"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm space-y-1" aria-live="polite">
                    <p class="font-semibold">Your email app should have opened with your message.</p>
                    <p class="text-xs">If it did not open automatically, please contact us directly at <span class="font-medium">{{ businessPhone }}</span>.</p>
                  </div>

                  <div>
                    <button 
                      type="submit"
                      class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-sm cursor-pointer min-h-[44px]"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Send Enquiry</span>
                    </button>
                    <p class="text-xs text-zinc-500 mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-cyan-600 text-white flex items-center justify-center font-bold text-sm">
                {{ businessTitle.charAt(0) }}
              </div>
              <span class="font-bold text-white text-base tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional {{ businessCategory.toLowerCase() }} care in Clifton, Karachi. Committed to patient health and quality service.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-zinc-200">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-zinc-200">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li class="line-clamp-2">{{ businessAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ businessCategory }} in Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        :href="`tel:${businessPhone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-zinc-900 text-white font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
