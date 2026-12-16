<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineOgImage,
  defineLocalBusiness,
  defineWebPage,
  defineWebSite
} from '#imports'

/**
 * PAGE METADATA & CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & DEFENSIVE NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with defensive access
const b = computed(() => live.value || {})

/**
 * REUSABLE UTILITIES
 */
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Magna Carta Law Chamber')
const category = computed(() => cleanString(b.value?.category) || 'Attorney')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')

/**
 * BRANDING & VISUALS
 */
const brandColor = {
  primary: '#1e3a8a', // Deep Blue for Authority
  dark: '#1e1b4b',
  soft: '#eff6ff',
  ink: '#1e3a8a',
  accent: '#b45309' // Amber/Gold for Legal Excellence
}

/**
 * SEO & STRUCTURED DATA
 */
useSeoMeta({
  title: `${businessTitle.value} | Expert ${category.value} in ${city.value}`,
  description: `Professional legal services and immigration consultancy in ${city.value}. Specializing in UK visa applications with a 4.9-star track record of success.`,
  ogTitle: `${businessTitle.value} | Legal & Immigration Experts`,
  ogDescription: `Highly rated law chamber in Lahore specializing in immigration and legal advisory. Professional counsel with proven success.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

useSchemaOrg([
  defineWebSite({ name: businessTitle.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude)
    },
    telephone: phone.value,
    url: cleanString(b.value?.web_site) || undefined,
    image: cleanString(b.value?.thumbnail) || undefined,
    priceRange: '$$',
    aggregateRating: b.value?.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

/**
 * STATE & INTERACTIVITY
 */
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const handleContact = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'info@magnacartalaw.example' // Fallback or extracted
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * SECTION DATA
 */
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#contact' }
]

const services = [
  {
    title: 'Immigration & Visa Consultancy',
    description: 'Expert guidance for complex UK visa applications, family settlement, and immigration law with a high success rate.',
    icon: 'i-lucide-globe'
  },
  {
    title: 'Legal Representation',
    description: 'Dedicated professional services in civil and legal matters, ensuring your rights are protected with integrity.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Corporate Advisory',
    description: 'Strategic legal counsel for business entities, including compliance, documentation, and risk management.',
    icon: 'i-lucide-briefcase'
  }
]

const reviews = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw.slice(0, 6).map(r => ({
    id: r.review_id,
    name: cleanString(r.Name) || 'Valued Client',
    text: cleanString(r.text_original || r.Description),
    rating: safeNumber(r.Rating) || 5,
    date: r.published_at ? new Date(r.published_at).toLocaleDateString() : r.When,
    avatar: r.ProfilePicture
  })).filter(r => r.text.length > 5)
})

const mapUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_SEARCH&q=${lat},${lng}`
  }
  const addr = encodeURIComponent(address.value)
  return `https://maps.google.com/maps?q=${addr}&t=&z=15&ie=UTF8&iwloc=&output=embed`
})

const directionsUrl = computed(() => {
  const addr = encodeURIComponent(address.value)
  return `https://www.google.com/maps/dir/?api=1&destination=${addr}`
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900 selection:bg-blue-100 font-sans"
    :style="{
      '--brand': brandColor.primary,
      '--brand-dark': brandColor.dark,
      '--brand-soft': brandColor.soft,
      '--brand-ink': brandColor.ink,
      '--brand-accent': brandColor.accent
    }"
  >
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) flex items-center justify-center rounded-lg shadow-sm">
            <UIcon name="i-lucide-scale" class="text-white size-6" />
          </div>
          <span class="font-bold text-lg tracking-tight text-slate-800 uppercase leading-none hidden sm:block">
            {{ businessTitle }}
          </span>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.name }}
          </a>
          <UButton 
            v-if="phone"
            :to="`tel:${phone}`" 
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden bg-white border-t border-slate-100 px-4 py-6 flex flex-col gap-4 shadow-xl"
      >
        <a 
          v-for="link in navLinks" 
          :key="link.href" 
          :href="link.href" 
          @click="mobileMenuOpen = false"
          class="text-lg font-medium py-2 border-b border-slate-50"
        >
          {{ link.name }}
        </a>
        <UButton 
          v-if="phone"
          :to="`tel:${phone}`" 
          block 
          size="lg" 
          class="bg-(--brand) mt-4"
        >
          Consultation: {{ phone }}
        </UButton>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-24 px-4 overflow-hidden">
        <div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <UBadge variant="subtle" color="primary" class="rounded-full px-3 py-1 bg-(--brand-soft) text-(--brand-ink)">
              Trusted Legal & Immigration Experts
            </UBadge>
            
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 leading-tight tracking-tight text-balance">
              Professional <span class="text-(--brand-ink)">Legal Excellence</span> and Proven Success
            </h1>
            
            <p class="text-lg text-slate-600 max-w-lg leading-relaxed text-pretty">
              Magna Carta Law Chamber offers specialized immigration consultancy and professional legal representation in Lahore. With a focused specialization in UK visa applications and over 15 years of industry experience, we ensure a smooth, stress-free journey for your family settlement and legal matters.
            </p>

            <div class="flex flex-wrap gap-4">
              <UButton 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-blue-900/10"
                to="#contact"
              >
                Schedule Consultation
              </UButton>
              <UButton 
                v-if="phone"
                variant="outline" 
                size="xl" 
                :to="`tel:${phone}`"
                class="border-slate-200 text-slate-700 hover:bg-slate-50"
              >
                Call {{ phone }}
              </UButton>
            </div>

            <!-- Stats -->
            <div class="pt-8 flex items-center gap-8 border-t border-slate-100">
              <div>
                <div class="text-2xl font-bold text-slate-900">4.9/5</div>
                <div class="text-sm text-slate-500">Client Rating</div>
              </div>
              <div class="w-px h-10 bg-slate-100"></div>
              <div>
                <div class="text-2xl font-bold text-slate-900">55+</div>
                <div class="text-sm text-slate-500">Success Stories</div>
              </div>
              <div class="w-px h-10 bg-slate-100"></div>
              <div>
                <div class="text-2xl font-bold text-slate-900">15+</div>
                <div class="text-sm text-slate-500">Years Experience</div>
              </div>
            </div>
          </div>

          <div class="relative lg:block">
            <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl relative">
              <img 
                v-if="b.thumbnail"
                :src="b.thumbnail" 
                :alt="businessTitle" 
                class="w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              />
              <img 
                v-else
                src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop" 
                alt="Legal services" 
                class="w-full h-full object-cover"
                loading="eager"
              />
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent"></div>
            </div>
            <!-- Floating badge -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl hidden sm:flex items-center gap-4 border border-slate-50">
              <div class="size-12 bg-amber-100 rounded-full flex items-center justify-center text-amber-600">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <div class="font-bold text-slate-900">Verified success</div>
                <div class="text-sm text-slate-500">UK Visa Specialist</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl font-bold text-slate-900">Dedicated to Your Legal & Immigration Journey</h2>
              <p class="text-slate-600 leading-relaxed">
                Located in the heart of Lahore, Magna Carta Law Chamber has established itself as a beacon of reliability for those seeking legal and immigration advice. Our firm is recognized for its meticulous approach to documentation and its commitment to providing clear, transparent guidance to clients.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Whether you are navigating the complexities of international visa applications or require professional representation in local legal matters, our team combines extensive knowledge with a personalized touch that prioritizes your peace of mind.
              </p>
              <div class="grid sm:grid-cols-2 gap-4">
                <div v-for="attr in ['UK Visa Expertise', 'Clear Documentation', 'Expert Representation', 'Knowledgeable Solicitors']" :key="attr" class="flex items-center gap-2 text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle" class="text-(--brand-ink) size-5" />
                  {{ attr }}
                </div>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="aspect-square rounded-xl overflow-hidden shadow-md">
                <img src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop" alt="Legal office" class="w-full h-full object-cover" />
              </div>
              <div class="aspect-square rounded-xl overflow-hidden shadow-md mt-8">
                <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop" alt="Consultation" class="w-full h-full object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24">
        <div class="max-w-7xl mx-auto px-4 text-center space-y-4 mb-16">
          <h2 class="text-4xl font-bold text-slate-900">Comprehensive Legal Services</h2>
          <p class="text-slate-500 max-w-2xl mx-auto">Specialized support for all your legal and immigration needs, delivered with professionalism and deep expertise.</p>
        </div>
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-3 gap-8">
          <div 
            v-for="service in services" 
            :key="service.title"
            class="p-8 rounded-2xl bg-white border border-slate-100 shadow-xs hover:shadow-xl transition-all hover:-translate-y-1 group"
          >
            <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
              <UIcon :name="service.icon" class="size-7 text-(--brand-ink) group-hover:text-white" />
            </div>
            <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
            <p class="text-slate-500 leading-relaxed">{{ service.description }}</p>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <!-- Decoration -->
        <div class="absolute top-0 right-0 w-1/3 h-full bg-linear-to-l from-blue-900/20 to-transparent pointer-events-none"></div>
        
        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="font-bold text-xl">{{ b.review_rating }} Rating</span>
              </div>
              <h2 class="text-4xl font-bold">Trusted by Families in Pakistan</h2>
              <p class="text-slate-400 max-w-xl">Don't just take our word for it. Read the experiences of our clients who successfully navigated their visa and legal processes with us.</p>
            </div>
            <UButton 
              v-if="b.link" 
              :to="b.link" 
              variant="outline" 
              class="border-slate-700 text-white hover:bg-slate-800"
              target="_blank"
            >
              View All {{ b.review_count }} Reviews
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="review in reviews" 
              :key="review.id"
              class="bg-slate-800/50 backdrop-blur-sm p-6 rounded-xl border border-slate-700 h-full flex flex-col"
            >
              <div class="flex items-center gap-3 mb-4">
                <UAvatar 
                  :src="review.avatar" 
                  :alt="review.name" 
                  size="md"
                  class="bg-slate-700"
                />
                <div>
                  <div class="font-bold text-sm">{{ review.name }}</div>
                  <div class="text-xs text-slate-400">{{ review.date }}</div>
                </div>
              </div>
              <p class="text-slate-300 text-sm leading-relaxed grow line-clamp-6 italic">
                "{{ review.text }}"
              </p>
              <div class="mt-4 pt-4 border-t border-slate-700 flex justify-between items-center">
                <div class="flex text-amber-500">
                  <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                </div>
                <span class="text-[10px] uppercase tracking-widest text-slate-500">Verified client</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 text-center space-y-8">
          <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Ready to Start Your Application?</h2>
          <p class="text-lg text-slate-600">Our solicitors are ready to provide the clear guidance you need for a successful legal outcome.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton 
              size="xl" 
              class="bg-(--brand) hover:bg-(--brand-dark) px-10"
              to="#contact"
            >
              Enquire Now
            </UButton>
            <UButton 
              v-if="phone"
              variant="link" 
              size="xl" 
              :to="`tel:${phone}`"
              class="text-(--brand-ink)"
            >
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact & Hours & Map -->
      <section id="contact" class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Left: Info & Map -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-3xl font-bold text-slate-900">Visit Our Chambers</h2>
                <p class="text-slate-500">Conveniently located at Hajvery Centre in Lahore. Our doors are open for scheduled consultations during business hours.</p>
                
                <div class="grid gap-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-(--brand-soft) rounded-lg flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="text-(--brand-ink) size-5" />
                    </div>
                    <div>
                      <div class="font-bold text-slate-900">Address</div>
                      <p class="text-sm text-slate-500">{{ address || 'Lahore, Pakistan' }}</p>
                      <a :href="directionsUrl" target="_blank" class="text-sm font-medium text-(--brand-ink) hover:underline mt-1 inline-block">
                        Get Directions
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-(--brand-soft) rounded-lg flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="text-(--brand-ink) size-5" />
                    </div>
                    <div class="grow">
                      <div class="font-bold text-slate-900">Business Hours</div>
                      <div class="mt-2 space-y-1">
                        <div 
                          v-for="(hours, day) in b.open_hours" 
                          :key="day" 
                          class="flex justify-between text-sm py-1 border-b border-slate-50 last:border-0"
                          :class="{ 'font-bold text-(--brand-ink)': day === todayDay }"
                        >
                          <span>{{ day }}</span>
                          <span>{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="rounded-2xl overflow-hidden border border-slate-100 shadow-lg bg-slate-50 h-[300px]">
                <iframe 
                  :src="mapUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>

            <!-- Right: Form -->
            <div class="bg-white p-8 md:p-12 rounded-3xl border border-slate-100 shadow-xl space-y-8">
              <div class="space-y-2">
                <h3 class="text-2xl font-bold text-slate-900">Send an Enquiry</h3>
                <p class="text-sm text-slate-500">Provide your details below and we will get back to you as soon as possible.</p>
              </div>

              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-1.5">
                  <label for="name" class="text-sm font-semibold text-slate-700">Full Name</label>
                  <input 
                    id="name" 
                    v-model="contactForm.name" 
                    type="text" 
                    required 
                    maxlength="100"
                    placeholder="Enter your name"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                  />
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="email" class="text-sm font-semibold text-slate-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="contactForm.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-1.5">
                    <label for="phone" class="text-sm font-semibold text-slate-700">Phone Number</label>
                    <input 
                      id="phone" 
                      v-model="contactForm.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="+92..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="text-sm font-semibold text-slate-700">How can we help?</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Tell us about your legal or visa requirements..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :loading="formStatus === 'sending'"
                    :disabled="formStatus === 'success'"
                    class="bg-(--brand) hover:bg-(--brand-dark) py-4"
                  >
                    {{ formStatus === 'success' ? 'Email App Opened' : 'Submit Enquiry' }}
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm border border-green-100 animate-in fade-in slide-in-from-top-2" aria-live="polite">
                  <div class="flex gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <div>
                      <strong>Your email application should have opened.</strong><br />
                      If it did not, please email us directly at info@magnacartalaw.example
                    </div>
                  </div>
                </div>
                
                <p class="text-[11px] text-slate-400 text-center px-4 leading-normal italic">
                  Note: This form opens your configured email application with the message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden">
              <summary class="p-6 cursor-pointer font-bold list-none flex justify-between items-center group-open:bg-slate-50 transition-colors">
                What visa categories do you specialize in?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-600 border-t border-slate-100">
                We have a high specialization and proven track record in UK visa applications, including family settlement, visitor visas, and parent visas. We also provide general immigration advice for various categories.
              </div>
            </details>
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden">
              <summary class="p-6 cursor-pointer font-bold list-none flex justify-between items-center group-open:bg-slate-50 transition-colors">
                Where are your chambers located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-600 border-t border-slate-100">
                Our offices are located on the 1st floor of Hajvery Centre, 15 A Queen's Road, Block B Jinnah Town, Lahore.
              </div>
            </details>
            <details v-if="phone" class="group bg-white rounded-xl border border-slate-200 overflow-hidden">
              <summary class="p-6 cursor-pointer font-bold list-none flex justify-between items-center group-open:bg-slate-50 transition-colors">
                How can I book a consultation?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-600 border-t border-slate-100">
                You can book a consultation by calling us directly at {{ phone }} or by using our enquiry form above. We recommend scheduling in advance for a dedicated solicitor session.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 lg:grid-cols-4 gap-12 border-b border-slate-800 pb-16">
        <div class="space-y-6">
          <div class="flex items-center gap-2">
            <div class="size-8 bg-(--brand) flex items-center justify-center rounded-md">
              <UIcon name="i-lucide-scale" class="text-white size-5" />
            </div>
            <span class="font-bold text-lg uppercase">{{ businessTitle }}</span>
          </div>
          <p class="text-slate-400 text-sm leading-relaxed">
            Leading legal and immigration consultancy in Lahore. Specializing in family visa success and professional legal representation for over 15 years.
          </p>
        </div>

        <div class="space-y-6">
          <h4 class="font-bold text-sm uppercase tracking-widest text-slate-500">Navigation</h4>
          <ul class="space-y-3">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" class="text-slate-400 hover:text-white transition-colors text-sm">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div class="space-y-6">
          <h4 class="font-bold text-sm uppercase tracking-widest text-slate-500">Contact</h4>
          <ul class="space-y-3 text-sm text-slate-400">
            <li v-if="phone" class="flex items-center gap-2">
              <UIcon name="i-lucide-phone" class="size-4" />
              {{ phone }}
            </li>
            <li class="flex items-start gap-2">
              <UIcon name="i-lucide-map-pin" class="size-4 mt-1" />
              <span class="leading-relaxed">{{ address }}</span>
            </li>
          </ul>
        </div>

        <div class="space-y-6">
          <h4 class="font-bold text-sm uppercase tracking-widest text-slate-500">Ratings</h4>
          <div class="flex items-center gap-2">
            <div class="text-3xl font-bold text-amber-500">{{ b.review_rating }}</div>
            <div>
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
              </div>
              <div class="text-[10px] text-slate-500 uppercase tracking-tighter">{{ b.review_count }} Verified Reviews</div>
            </div>
          </div>
        </div>
      </div>
      
      <div class="max-w-7xl mx-auto px-4 pt-12 flex flex-col md:flex-row justify-between items-center gap-6 text-xs text-slate-500">
        <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
        <div class="flex gap-8">
          <a v-if="b.link" :href="b.link" target="_blank" class="hover:text-white">View on Google Maps</a>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-4 left-4 right-4 z-40">
      <div class="bg-white rounded-2xl shadow-2xl border border-slate-100 p-3 flex gap-3 pb-[env(safe-area-inset-bottom)]">
        <UButton 
          v-if="phone"
          :to="`tel:${phone}`" 
          block 
          size="lg" 
          class="grow bg-(--brand) flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </UButton>
        <UButton 
          variant="soft" 
          block 
          size="lg" 
          :to="directionsUrl"
          target="_blank"
          class="grow bg-slate-100 text-slate-800 flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-map" class="size-5" />
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #1e1b4b;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
  --brand-accent: #b45309;
}

.font-sans {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}

@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-in {
  animation: fade-in 0.4s ease-out forwards;
}

/* Custom Scrollbar for better UX */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f1f5f9;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Accessibility */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
  .animate-in {
    animation: none;
  }
  .transition-all {
    transition: none !important;
  }
}
</style>
