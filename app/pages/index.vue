<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const EMBEDDED_DATA = {
  longitude: 74.3157301,
  latitude: 31.560773,
  input_id: '539bb479-00ab-49a4-a9b9-233f59e27e52',
  link: 'https://www.google.com/maps/place/Ghani+House/data=!4m7!3m6!1s0x39191d2ddde9aadd:0xd6bbee205bffcc6!8m2!3d31.560773!4d74.3157301!16s%2Fg%2F11sk4t8sf3!19sChIJ3arp3S0dGTkRxvy_BeK-aw0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  cid: '967076422969457862',
  title: 'Ghani House',
  categories: [
    'Law firm',
    'Civil law attorney',
    'Corporate office',
    'Criminal justice attorney',
    'Family law attorney',
    'Lawyers association',
    'Legal affairs bureau',
    'Legal services'
  ],
  category: 'Law firm',
  address: 'U-4, Ghani House, Mecca Tower, 13 Fane Rd, near Lahore High Court, Mozang Chungi, Lahore, 54000, Pakistan',
  open_hours: {
    Friday: ['Open 24 hours'],
    Monday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Closed'],
    Thursday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours']
  },
  popular_times: {},
  web_site: '',
  phone: '+92 306 2887462',
  plus_code: 'H868+87 Lahore, Pakistan',
  review_count: 10,
  review_rating: 5,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 10
  },
  timezone: 'Asia/Karachi',
  price_range: '',
  place_id: 'ChIJ3arp3S0dGTkRxvy_BeK-aw0',
  images: [],
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcSihnc7ui4F7UkuxnF_448c50IAI2So8CLzeBtedhdEXqm0lqVqRJJCylUWA8rZWfq9MTs7chprovlNvUM-xyFjlC20D_DmwLpJDSq685V2SF142THFjQRa2AE-dJW-zHHfnFnh-5OqSL-=w408-h240-k-no',
  complete_address: {
    borough: 'Mozang Chungi',
    street: 'U-4, Mecca Tower, 13 Fane Rd, near Lahore High Court',
    city: 'Lahore',
    postal_code: '54000',
    state: '',
    country: 'PK'
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Assistive hearing loop', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: false },
        { name: 'Wheelchair accessible seating', enabled: false }
      ]
    }
  ],
  user_reviews: [
    {
      Name: 'Mian Adnan Pakistan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUtKptDbnmJ8Ej7IJz7s2fFhAL7viSickzowMmJ5d-1DewZ1XM=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'It is a good and trustworthy law firm for all.\nMy choice is best, it comes to my mind after visiting the law firm and I got results according to my will.\nI strongly recommend this for you.',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNfbVliSzdBRRAB',
      text_original: 'It is a good and trustworthy law firm for all.\nMy choice is best, it comes to my mind after visiting the law firm and I got results according to my will.\nI strongly recommend this for you.',
      published_at: '2025-01-17T10:49:50.930126Z'
    },
    {
      Name: 'Irfan Bhatti',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocILGJwbfcqvXYnqe4eyhzByYUtUKhkqvRxkFLO1ArdToOxsPw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'This is an outclass law firm.\nI meet very energetic advocates here they are professionals and deal with their clients in a professional atmosphere. I recommend to everyone for their legal issues contact with that firm',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUQzNmVtZEtREAE',
      text_original: 'This is an outclass law firm.\nI meet very energetic advocates here they are professionals and deal with their clients in a professional atmosphere. I recommend to everyone for their legal issues contact with that firm',
      published_at: '2024-11-16T12:03:18.32012Z'
    },
    {
      Name: 'Media Zone',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWmSTn5AqIYOboWsVZHf0JF0TCw51-DWlZCjzdAocuK-wQ7J4xr=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "This is the best Law Firm in Lahore, Pakistan. I have a very good experience working with Sehaan Rizwan Lawyer's and Associates Lahore",
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNxMC02WThBRRAB',
      text_original: "This is the best Law Firm in Lahore, Pakistan. I have a very good experience working with Sehaan Rizwan Lawyer's and Associates Lahore",
      published_at: '2023-05-25T11:57:34.915227Z'
    },
    {
      Name: 'MUHAMMAD AHMED',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKpou6lfi064ePANv63Uv1tPZo4iQHR8SAuvdOhI9vm4IXTiw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I have contacted Mr.Rizwan in regard to some case.I have found in him a very professional attitude and a very professional lawyer.....\nHighly recommended',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUNOdTc3MklnEAE',
      text_original: 'I have contacted Mr.Rizwan in regard to some case.I have found in him a very professional attitude and a very professional lawyer.....\nHighly recommended',
      published_at: '2024-01-18T08:25:43.300211Z'
    },
    {
      Name: 'Educational and Entertainment Stuff',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXZorKm9GG5f0Llz87zE6JL4S28G1ce3lpV8dJNDr8wbMs_y08=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'He is a really good and professional lawyer, I am very satisfied with his services.',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUN4bF8tdGl3RRAB',
      text_original: 'He is a really good and professional lawyer, I am very satisfied with his services.',
      published_at: '2023-05-28T08:11:59.823238Z'
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Single Data Source
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || EMBEDDED_DATA)

// Defensive Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Basic Business Facts
const title = computed(() => cleanString(b.value?.title) || 'Ghani House')
const category = computed(() => cleanString(b.value?.category) || 'Law Firm')
const categoriesList = computed(() => safeArray<string>(b.value?.categories).map(cleanString).filter(Boolean))
const addressString = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mozang Chungi')
const phone = computed(() => cleanString(b.value?.phone) || '+92 306 2887462')
const phoneTel = computed(() => phone.value.replace(/[^\d+]/g, ''))
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressString.value || title.value)}`)
const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))

const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 10)

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber((b.value as Record<string, unknown>)?.longtitude))

const embedMapUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (addressString.value) {
    return `https://www.google.com/maps?q=${encodeURIComponent(addressString.value)}&output=embed`
  }
  return ''
})

// Features & Attributes
const enabledAttributes = computed(() => {
  const result: string[] = []
  const aboutGroups = safeArray<{ name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  for (const group of aboutGroups) {
    const opts = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        result.push(cleanString(opt.name))
      }
    }
  }
  return result
})

// Reviews Processing
interface ReviewItem {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  Description?: string
  text_original?: string
  published_at?: string
}

const reviewsList = computed(() => {
  const raw = safeArray<ReviewItem>(b.value?.user_reviews)
  const seen = new Set<string>()
  const list: Array<{
    id: string
    name: string
    avatar: string
    rating: number
    text: string
    date: string
    initials: string
  }> = []

  for (const item of raw) {
    const id = cleanString(item?.review_id) || Math.random().toString()
    if (seen.has(id)) continue
    seen.add(id)

    const text = cleanString(item?.text_original) || cleanString(item?.Description)
    if (!text) continue

    const name = cleanString(item?.Name) || 'Verified Client'
    const avatar = cleanString(item?.ProfilePicture)
    const itemRating = safeNumber(item?.Rating) || 5
    const pubDate = cleanString(item?.published_at)

    let formattedDate = ''
    if (pubDate) {
      try {
        const d = new Date(pubDate)
        if (!isNaN(d.getTime())) {
          formattedDate = d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
        }
      } catch {
        formattedDate = ''
      }
    }

    const nameParts = name.split(' ').filter(Boolean)
    const initials = nameParts.length >= 2
      ? `${nameParts[0][0]}${nameParts[1][0]}`.toUpperCase()
      : (nameParts[0]?.[0] || 'C').toUpperCase()

    list.push({
      id,
      name,
      avatar,
      rating: itemRating,
      text,
      date: formattedDate,
      initials
    })
  }

  return list.slice(0, 6)
})

// Hours Processing
const hoursObj = computed(() => (b.value?.open_hours || {}) as Record<string, string[]>)
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const todayName = ref<string>('')
onMounted(() => {
  try {
    const d = new Date()
    const dayStr = d.toLocaleDateString('en-US', { weekday: 'long', timeZone: cleanString(b.value?.timezone) || 'Asia/Karachi' })
    todayName.value = dayStr
  } catch {
    todayName.value = ''
  }
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Image Error Handling
const brokenImages = ref<Record<string, boolean>>({})
function onImgError(key: string) {
  brokenImages.value[key] = true
}

// Contact Form State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')
const formSubmittedEmail = ref('')

function handleFormSubmit() {
  formErrorMessage.value = ''
  
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    return
  }

  const nameClean = cleanString(formState.value.name)
  const emailClean = cleanString(formState.value.email)
  const messageClean = cleanString(formState.value.message)
  const phoneClean = cleanString(formState.value.phone)

  if (!nameClean) {
    formErrorMessage.value = 'Please enter your full name.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailClean || !emailRegex.test(emailClean)) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  if (!messageClean) {
    formErrorMessage.value = 'Please provide details regarding your legal enquiry.'
    return
  }

  // Target recipient email or fallback
  const recipientEmail = cleanString(b.value?.emails?.[0]) || 'info@ghanihouse.com'

  const subject = encodeURIComponent(`Legal Enquiry from ${nameClean} via Website`)
  const bodyText = `Name: ${nameClean}\nEmail: ${emailClean}\nPhone: ${phoneClean || 'Not provided'}\n\nMessage:\n${messageClean}`
  const body = encodeURIComponent(bodyText)

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  formSubmittedEmail.value = emailClean
  formStatus.value = 'sending'

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formErrorMessage.value = 'Could not open your email application. Please contact us directly by phone or email.'
    formStatus.value = 'error'
  }
}

// SEO Config
const pageTitle = `${title.value} | ${category.value} near Lahore High Court, ${city.value}`
const pageDescription = `Official website of ${title.value}, premier ${category.value} at 13 Fane Rd, Lahore. Dedicated legal representation in Civil, Corporate, Criminal, and Family Law.`

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
import { defineLocalBusiness, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || addressString.value,
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: 'PK'
    },
    geo: (lat.value !== null && lng.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: phone.value,
    url: mapsUrl.value,
    aggregateRating: rating.value ? {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-800 selection:text-white"
    style="--brand: #1e3a8a; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e3a8a;"
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-slate-900 text-white rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-amber-500"
    >
      Skip to main content
    </a>

    <!-- Top Utility Bar -->
    <div class="bg-slate-950 text-slate-300 text-xs py-2 px-4 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
        <div class="flex items-center gap-4 text-center sm:text-left">
          <span class="flex items-center gap-1.5 font-medium text-amber-400">
            <UIcon name="i-lucide-map-pin" class="size-3.5 shrink-0" aria-hidden="true" />
            <span>Near Lahore High Court, {{ borough }}, {{ city }}</span>
          </span>
          <span class="hidden md:inline text-slate-600">|</span>
          <span class="hidden md:flex items-center gap-1.5">
            <UIcon name="i-lucide-clock" class="size-3.5 text-slate-400" aria-hidden="true" />
            <span>Available 24 Hours (Fri - Thu)</span>
          </span>
        </div>
        <div class="flex items-center gap-4">
          <a :href="`tel:${phoneTel}`" class="flex items-center gap-1.5 hover:text-white transition-colors">
            <UIcon name="i-lucide-phone" class="size-3.5 text-amber-400" aria-hidden="true" />
            <span class="font-semibold text-white">{{ phone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Main Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Logo / Brand Title -->
        <a href="#top" class="flex items-center gap-3 group">
          <div class="size-11 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center font-serif font-bold text-xl shadow-md group-hover:bg-slate-800 transition-colors shrink-0">
            GH
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-slate-950 group-hover:text-blue-900 transition-colors">
              {{ title }}
            </span>
            <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">
              Advocates & Legal Consultants
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden lg:flex items-center gap-7 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-blue-900 transition-colors py-2">About Firm</a>
          <a href="#practice-areas" class="hover:text-blue-900 transition-colors py-2">Practice Areas</a>
          <a href="#why-us" class="hover:text-blue-900 transition-colors py-2">Why Choose Us</a>
          <a href="#reviews" class="hover:text-blue-900 transition-colors py-2">Client Reviews</a>
          <a href="#hours" class="hover:text-blue-900 transition-colors py-2">Hours</a>
          <a href="#location" class="hover:text-blue-900 transition-colors py-2">Location</a>
          <a href="#faq" class="hover:text-blue-900 transition-colors py-2">FAQ</a>
        </nav>

        <!-- CTA Header Button -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            href="#contact" 
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm transition-all shadow-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-scale" class="size-4 text-amber-400" aria-hidden="true" />
            <span>Consult Advocates</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          type="button" 
          class="lg:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="lg:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-3 shadow-xl"
      >
        <div class="flex flex-col space-y-2 text-base font-medium text-slate-800">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">About Firm</a>
          <a href="#practice-areas" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Practice Areas</a>
          <a href="#why-us" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Why Choose Us</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Client Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Opening Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">Location & Map</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md bg-slate-900 text-white text-center font-semibold mt-2">Contact Advocates</a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="top" class="relative bg-slate-950 text-white overflow-hidden py-16 sm:py-24 lg:py-28">
        <!-- Subtle Pattern & Accent Background -->
        <div class="absolute inset-0 opacity-15 bg-[radial-gradient(#94a3b8_1px,transparent_1px)] [background-size:16px_16px]" aria-hidden="true"></div>
        <div class="absolute top-0 right-0 -translate-y-12 translate-x-12 size-96 bg-blue-900/40 rounded-full blur-3xl pointer-events-none" aria-hidden="true"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Left Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              
              <!-- Badges -->
              <div class="inline-flex flex-wrap items-center gap-2">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-slate-800 text-amber-400 text-xs font-semibold tracking-wide border border-slate-700">
                  <UIcon name="i-lucide-award" class="size-3.5" aria-hidden="true" />
                  <span>5.0 Star Rated Law Firm</span>
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-blue-950/80 text-blue-300 text-xs font-medium border border-blue-800">
                  <UIcon name="i-lucide-landmark" class="size-3.5" aria-hidden="true" />
                  <span>Lahore High Court Vicinity</span>
                </span>
              </div>

              <!-- Main Heading -->
              <h1 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-extrabold text-white tracking-tight leading-tight text-balance">
                Trusted Legal Advocacy & Trial Counsel in Lahore
              </h1>

              <!-- Subtitle -->
              <p class="text-base sm:text-lg text-slate-300 max-w-2xl text-pretty leading-relaxed">
                {{ title }} provides experienced, energetic, and highly professional legal services across Civil, Corporate, Criminal defense, and Family law matters. Conveniently situated at Mecca Tower near Lahore High Court.
              </p>

              <!-- CTA Group -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold text-base shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-amber-400"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Request Legal Consultation</span>
                </a>
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium text-base border border-slate-700 transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 text-amber-400 shrink-0" aria-hidden="true" />
                  <span>Find Our Office</span>
                </a>
              </div>

              <!-- Quick Trust Points -->
              <div class="pt-6 border-t border-slate-800/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs text-slate-400">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-amber-400 shrink-0" aria-hidden="true" />
                  <span>Verified Advocates</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-amber-400 shrink-0" aria-hidden="true" />
                  <span>Client Confidentiality</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-clock" class="size-4 text-amber-400 shrink-0" aria-hidden="true" />
                  <span>Round-the-Clock Advice</span>
                </div>
              </div>
            </div>

            <!-- Hero Right Card / Imagery -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl bg-slate-900 border border-slate-800 p-6 sm:p-8 shadow-2xl">
                <!-- Decorative Gavel Graphic -->
                <div class="flex items-center justify-between pb-6 border-b border-slate-800">
                  <div class="size-12 rounded-xl bg-amber-500/10 border border-amber-500/20 text-amber-400 flex items-center justify-center">
                    <UIcon name="i-lucide-scale" class="size-6" aria-hidden="true" />
                  </div>
                  <div class="text-right">
                    <span class="block text-2xl font-bold font-serif text-white">5.0 / 5.0</span>
                    <span class="text-xs text-slate-400">10 Verified Google Reviews</span>
                  </div>
                </div>

                <!-- Office Location Card / Image Preview -->
                <div v-if="thumbnailImg && !brokenImages['hero']" class="mt-6 rounded-xl overflow-hidden border border-slate-800 bg-slate-950 aspect-video relative">
                  <img 
                    :src="thumbnailImg" 
                    :alt="`${title} office premises in Lahore`"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    @error="onImgError('hero')"
                  />
                  <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent"></div>
                  <div class="absolute bottom-3 left-3 right-3 text-xs text-slate-200 font-medium">
                    Mecca Tower, 13 Fane Rd, Lahore
                  </div>
                </div>

                <!-- Strategic Office Details -->
                <div class="mt-6 space-y-3 text-sm text-slate-300">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <p><strong class="text-white">Address:</strong> {{ addressString }}</p>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone-call" class="size-5 text-amber-400 shrink-0" aria-hidden="true" />
                    <p><strong class="text-white">Direct Line:</strong> <a :href="`tel:${phoneTel}`" class="hover:underline text-amber-300">{{ phone }}</a></p>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-briefcase" class="size-5 text-amber-400 shrink-0" aria-hidden="true" />
                    <p><strong class="text-white">Specialization:</strong> Civil, Corporate & Trial Practice</p>
                  </div>
                </div>

                <!-- Action Button in Hero Card -->
                <a 
                  :href="`tel:${phoneTel}`"
                  class="mt-6 w-full inline-flex items-center justify-center gap-2 py-3 rounded-lg bg-slate-800 hover:bg-slate-700 text-white font-medium text-sm border border-slate-700 transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
                  <span>Call Advocate Immediately</span>
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-y border-slate-200 py-8 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-slate-100">
            
            <div class="px-2">
              <span class="block font-serif text-3xl font-bold text-slate-900">100%</span>
              <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1 block">5-Star Client Satisfaction</span>
            </div>

            <div class="px-2">
              <span class="block font-serif text-3xl font-bold text-slate-900">24 / 7</span>
              <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1 block">Open Fri - Thu</span>
            </div>

            <div class="px-2">
              <span class="block font-serif text-3xl font-bold text-slate-900">Fane Rd</span>
              <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1 block">Near Lahore High Court</span>
            </div>

            <div class="px-2">
              <span class="block font-serif text-3xl font-bold text-slate-900">Full</span>
              <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1 block">Civil & Criminal Advocacy</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Firm Section -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Narrative -->
            <div class="lg:col-span-7 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold uppercase tracking-widest text-blue-900">Established Legal Chambers</span>
                <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-950">
                  Dedicated Legal Defense & Legal Counsel in Lahore
                </h2>
              </div>

              <p class="text-slate-700 leading-relaxed text-base">
                Located in Mozang Chungi right near the prestigious Lahore High Court, <strong>{{ title }}</strong> is a legal practice known for thorough case preparation, strategic legal counsel, and energetic representation in courts across Pakistan.
              </p>

              <p class="text-slate-700 leading-relaxed text-base">
                Whether dealing with complex civil litigation, corporate office counsel, family legal disputes, or criminal justice defense, our advocates approach every matter with meticulous attention to statutory details and unyielding commitment to our clients' rights.
              </p>

              <!-- Enabled Attributes -->
              <div v-if="enabledAttributes.length > 0" class="pt-4 border-t border-slate-200">
                <h3 class="text-sm font-semibold text-slate-900 mb-3">Facility & Office Amenities</h3>
                <div class="flex flex-wrap gap-2">
                  <span 
                    v-for="(attr, idx) in enabledAttributes" 
                    :key="idx"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-blue-50 text-blue-900 text-xs font-medium border border-blue-200"
                  >
                    <UIcon name="i-lucide-check" class="size-4 text-blue-700" />
                    <span>{{ attr }}</span>
                  </span>
                </div>
              </div>

              <div class="pt-4 flex items-center gap-4">
                <a href="#contact" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm">
                  <span>Schedule Office Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Right Box: Key Pillars -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
              <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                Our Professional Commitments
              </h3>

              <div class="space-y-4">
                <div class="flex gap-4">
                  <div class="size-10 rounded-lg bg-amber-50 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-shield-check" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Trustworthy Legal Representation</h4>
                    <p class="text-xs text-slate-600 mt-1">Providing legal remedies tailored precisely to case requirements and statutory provisions.</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-10 rounded-lg bg-blue-50 text-blue-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-users" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Energetic & Seasoned Advocates</h4>
                    <p class="text-xs text-slate-600 mt-1">Experienced legal minds providing professional counsel in a respectful, client-focused environment.</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-10 rounded-lg bg-emerald-50 text-emerald-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-landmark" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Proximity to High Court</h4>
                    <p class="text-xs text-slate-600 mt-1">Conveniently situated at Fane Road, ensuring prompt court filings and seamless litigation management.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Practice Areas Section -->
      <section id="practice-areas" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-widest text-blue-900">Legal Capabilities</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-950">
              Comprehensive Practice Areas & Legal Services
            </h2>
            <p class="text-slate-600 text-base">
              Providing structured legal advice, document drafting, advocacy, and court representation across primary areas of Pakistani law.
            </p>
          </div>

          <!-- Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            
            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all space-y-3">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Civil Law & Property Attorney</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Expert handling of property disputes, civil suits, contract enforcement, land title verification, stay orders, and injunctions.
              </p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all space-y-3">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-building-2" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Corporate Office Counsel</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Legal drafting, corporate compliance, commercial agreement reviews, partnership disputes, and business advisory services.
              </p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all space-y-3">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Criminal Justice Attorney</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Strong legal defense, bail applications, trial court proceedings, police inquiry representation, and criminal appeals.
              </p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all space-y-3">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Family Law Attorney</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Compassionate representation in matrimonial disputes, custody matters, maintenance claims, inheritance, and family settlements.
              </p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all space-y-3">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Legal Affairs Bureau</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Comprehensive legal documentation, affidavit drafting, power of attorney execution, and official statutory filings.
              </p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all space-y-3">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-landmark" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Lawyers Association & Appeals</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Representation before High Court benches, appellate forums, and legal associations in Lahore.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us (Feedback-Backed) -->
      <section id="why-us" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mx-auto text-center space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-widest text-amber-400">Client Feedback & Experience</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white">
              Why Clients Trust {{ title }}
            </h2>
            <p class="text-slate-400 text-base">
              Reflected directly in verified client experiences and court outcomes.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-6 rounded-xl bg-slate-950 border border-slate-800 space-y-3">
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <h3 class="font-serif text-xl font-bold text-white">Results-Oriented Legal Guidance</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Reviewers consistently highlight achieving practical legal remedies and desired case outcomes when consulting our firm.
              </p>
              <p class="text-xs text-amber-300 italic pt-2">"Got results according to my will" — Verified Review</p>
            </div>

            <div class="p-6 rounded-xl bg-slate-950 border border-slate-800 space-y-3">
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <h3 class="font-serif text-xl font-bold text-white">Professional & Energetic Advocates</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Clients emphasize our courteous, professional environment and the energetic dedication of our advocates during proceedings.
              </p>
              <p class="text-xs text-amber-300 italic pt-2">"Deal with clients in a professional atmosphere" — Verified Review</p>
            </div>

            <div class="p-6 rounded-xl bg-slate-950 border border-slate-800 space-y-3">
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <h3 class="font-serif text-xl font-bold text-white">Trustworthy & Reliable Consultation</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Honest legal assessments with transparent advice regarding rights, procedural timelines, and case strategies.
              </p>
              <p class="text-xs text-amber-300 italic pt-2">"Good and trustworthy law firm for all" — Verified Review</p>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-Page Call to Action -->
      <section class="py-12 bg-amber-500 text-slate-950">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="space-y-1 text-center md:text-left">
            <h2 class="font-serif text-2xl sm:text-3xl font-bold">Facing an Urgent Legal Matter in Lahore?</h2>
            <p class="text-slate-900 text-sm font-medium">Contact Ghani House Advocates near Lahore High Court for professional legal advice.</p>
          </div>
          <div class="flex items-center gap-3 shrink-0">
            <a 
              :href="`tel:${phoneTel}`"
              class="px-6 py-3 rounded-lg bg-slate-950 hover:bg-slate-900 text-white font-semibold text-sm transition-colors shadow-md"
            >
              Call {{ phone }}
            </a>
            <a 
              href="#contact"
              class="px-6 py-3 rounded-lg bg-white hover:bg-slate-100 text-slate-950 font-semibold text-sm border border-slate-300 transition-colors"
            >
              Send Message
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Rating Summary Header -->
          <div class="flex flex-col md:flex-row items-start md:items-end justify-between gap-6 mb-12">
            <div>
              <span class="text-xs font-bold uppercase tracking-widest text-blue-900">Verified Testimonials</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-950 mt-1">
                Selected Client Reviews
              </h2>
              <p class="text-slate-600 text-sm mt-1">Authentic feedback submitted by clients on Google Business Profile.</p>
            </div>

            <!-- Overall Rating Box -->
            <div class="flex items-center gap-4 bg-white px-5 py-3 rounded-xl border border-slate-200 shadow-2xs shrink-0">
              <span class="font-serif text-4xl font-bold text-slate-950">{{ rating.toFixed(1) }}</span>
              <div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs font-medium text-slate-500 mt-0.5 block">Based on {{ reviewCount }} reviews</span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id"
              class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Stars -->
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                </div>

                <!-- Review Text -->
                <p class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">
                  "{{ rev.text }}"
                </p>
              </div>

              <!-- Author Meta -->
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-9 rounded-full bg-slate-800 text-amber-400 flex items-center justify-center font-bold text-xs shrink-0 overflow-hidden">
                    <img 
                      v-if="rev.avatar && !brokenImages[rev.id]"
                      :src="rev.avatar" 
                      :alt="rev.name" 
                      class="w-full h-full object-cover"
                      loading="lazy"
                      @error="onImgError(rev.id)"
                    />
                    <span v-else>{{ rev.initials }}</span>
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-900">{{ rev.name }}</span>
                    <span class="text-[11px] text-slate-500">Google Verified Client</span>
                  </div>
                </div>

                <span v-if="rev.date" class="text-[11px] text-slate-400">{{ rev.date }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours & Operational Info -->
      <section id="hours" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-blue-900">Operational Availability</span>
              <h2 class="font-serif text-3xl font-bold text-slate-950">
                Chambers Opening Hours
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Legal emergencies and urgent court filings require timely attention. Our offices maintain 24-hour operational availability Friday through Thursday for client consultations and legal assistance.
              </p>

              <div class="p-4 rounded-lg bg-amber-50 border border-amber-200 text-amber-900 text-xs flex items-start gap-3">
                <UIcon name="i-lucide-info" class="size-5 text-amber-700 shrink-0 mt-0.5" />
                <p>For urgent court matters outside standard business hours, please contact our direct advocate helpline at <strong>{{ phone }}</strong>.</p>
              </div>
            </div>

            <!-- Hours Table Card -->
            <div class="lg:col-span-6 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs">
              <div class="flex items-center justify-between pb-4 border-b border-slate-200 mb-4">
                <span class="font-serif font-bold text-slate-900 text-lg">Weekly Schedule</span>
                <span class="text-xs font-medium text-slate-500">Timezone: {{ cleanString(b?.timezone) || 'Asia/Karachi' }}</span>
              </div>

              <div class="divide-y divide-slate-200/60">
                <div 
                  v-for="day in daysOfWeek" 
                  :key="day"
                  class="py-3 flex items-center justify-between text-sm"
                  :class="{ 'bg-blue-50/70 -mx-3 px-3 rounded-md font-semibold text-blue-900': todayName === day }"
                >
                  <div class="flex items-center gap-2">
                    <span>{{ day }}</span>
                    <span v-if="todayName === day" class="text-[10px] uppercase font-bold px-1.5 py-0.5 bg-blue-900 text-white rounded">Today</span>
                  </div>
                  <span class="font-medium" :class="hoursObj[day]?.[0] === 'Closed' ? 'text-rose-600' : 'text-emerald-700'">
                    {{ hoursObj[day]?.[0] || 'Open 24 hours' }}
                  </span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Location & Google Maps Section -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-widest text-blue-900">Convenient Access</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-950">
              Office Location & Directions
            </h2>
            <p class="text-slate-600 text-base">
              Located in Mecca Tower at 13 Fane Road, in close proximity to the High Court in Mozang Chungi, Lahore.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address Info Box -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              
              <div class="space-y-4">
                <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-100 pb-3">
                  Address Details
                </h3>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-500 shrink-0 mt-1" />
                  <div>
                    <strong class="block text-slate-900 text-sm">Full Address:</strong>
                    <p class="text-sm text-slate-600 leading-relaxed">{{ addressString }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-building" class="size-5 text-amber-500 shrink-0 mt-1" />
                  <div>
                    <strong class="block text-slate-900 text-sm">Landmark & Building:</strong>
                    <p class="text-sm text-slate-600">U-4, Mecca Tower, near Lahore High Court</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-500 shrink-0 mt-1" />
                  <div>
                    <strong class="block text-slate-900 text-sm">Telephone:</strong>
                    <a :href="`tel:${phoneTel}`" class="text-sm text-blue-900 font-semibold hover:underline">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div v-if="cleanString(b?.plus_code)" class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-amber-500 shrink-0 mt-1" />
                  <div>
                    <strong class="block text-slate-900 text-sm">Plus Code:</strong>
                    <p class="text-sm text-slate-600">{{ cleanString(b?.plus_code) }}</p>
                  </div>
                </div>
              </div>

              <a 
                :href="mapsUrl" 
                target="_blank" 
                rel="noopener noreferrer"
                class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm transition-colors"
              >
                <UIcon name="i-lucide-external-link" class="size-4 text-amber-400" />
                <span>Open Directions in Google Maps</span>
              </a>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-xs h-[400px] relative">
              <iframe 
                v-if="embedMapUrl"
                :src="embedMapUrl"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer"
                title="Ghani House Office Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500 text-sm">
                Map location coordinates unavailable.
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Frequently Asked Questions -->
      <section id="faq" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-widest text-blue-900">Clarifications & Information</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-950">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 p-5 rounded-xl border border-slate-200 [&_svg]:open:-rotate-180">
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 cursor-pointer list-none">
                <span>What legal practice areas does {{ title }} specialize in?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform duration-200" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                {{ title }} provides legal representation across Civil law, Corporate office litigation, Criminal defense, Family law, legal documentation, and appellate practice.
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-xl border border-slate-200 [&_svg]:open:-rotate-180">
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 cursor-pointer list-none">
                <span>Where is your law firm located in Lahore?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform duration-200" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                Our office is located at U-4, Mecca Tower, 13 Fane Rd, near Lahore High Court, Mozang Chungi, Lahore (Postal Code: 54000).
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-xl border border-slate-200 [&_svg]:open:-rotate-180">
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 cursor-pointer list-none">
                <span>What are your consultation hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform duration-200" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                Our chambers operate 24 hours a day Friday through Thursday. The firm is closed on Sundays. Urgent legal phone consultations are available via phone.
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-xl border border-slate-200 [&_svg]:open:-rotate-180">
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 cursor-pointer list-none">
                <span>How can I schedule a legal consultation?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform duration-200" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                You can reach our advocates directly by calling <strong>{{ phone }}</strong>, visiting our office at Fane Road, or filling out the website enquiry form below.
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-xl border border-slate-200 [&_svg]:open:-rotate-180">
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 cursor-pointer list-none">
                <span>Is the office accessible for individuals with hearing impairments?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform duration-200" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                Yes, our office facilities include an assistive hearing loop for hearing-impaired clients.
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Enquiry Form -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Direct Info -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-amber-400">Direct Contact</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white">
                Get in Touch with Our Advocates
              </h2>
              <p class="text-slate-300 text-sm leading-relaxed">
                Contact our chambers for legal counsel or case evaluation. We welcome inquiries regarding civil disputes, corporate affairs, family legal matters, and trial litigation.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-800">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-slate-800 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400">Advocate Phone Helpline</span>
                    <a :href="`tel:${phoneTel}`" class="text-base font-bold text-white hover:text-amber-400 transition-colors">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-slate-800 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400">Chambers Location</span>
                    <span class="text-sm text-slate-200">{{ addressString }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-slate-800 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400">Office Hours</span>
                    <span class="text-sm text-slate-200">Open 24 Hours (Fri - Thu)</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-7 bg-white text-slate-900 p-6 sm:p-8 rounded-2xl shadow-xl">
              <h3 class="font-serif text-2xl font-bold text-slate-950 mb-2">Send a Confidential Enquiry</h3>
              <p class="text-xs text-slate-500 mb-6">
                Please provide your details below. This form opens your email client with your enquiry pre-filled for direct submission.
              </p>

              <!-- Feedback Messages -->
              <div 
                v-if="formErrorMessage" 
                class="mb-4 p-3 rounded-lg bg-rose-50 border border-rose-200 text-rose-800 text-xs flex items-center gap-2"
                aria-live="polite"
              >
                <UIcon name="i-lucide-alert-circle" class="size-4 shrink-0 text-rose-600" />
                <span>{{ formErrorMessage }}</span>
              </div>

              <div 
                v-if="formStatus === 'success'" 
                class="mb-4 p-4 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-900 text-sm space-y-1"
                aria-live="polite"
              >
                <p class="font-semibold flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600" />
                  Email Application Initialized
                </p>
                <p class="text-xs text-slate-600">
                  Your email application should have opened. If it did not, please email us directly or call {{ phone }}.
                </p>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-4">
                
                <!-- Honeypot Field -->
                <input 
                  type="text" 
                  name="website" 
                  v-model="formState.website" 
                  tabindex="-1" 
                  autocomplete="off" 
                  aria-hidden="true" 
                  class="sr-only"
                />

                <div>
                  <label for="form-name" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                    Your Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    id="form-name"
                    type="text" 
                    v-model="formState.name"
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="e.g. Adnan Ahmad"
                    class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="form-email" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-email"
                      type="email" 
                      v-model="formState.email"
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900"
                    />
                  </div>

                  <div>
                    <label for="form-phone" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number (Optional)
                    </label>
                    <input 
                      id="form-phone"
                      type="tel" 
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900"
                    />
                  </div>
                </div>

                <div>
                  <label for="form-message" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                    Details of Legal Matter <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="form-message"
                    v-model="formState.message"
                    rows="4"
                    required
                    maxlength="2000"
                    placeholder="Briefly describe your case or legal consultation requirements..."
                    class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-slate-900 resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full h-11 inline-flex items-center justify-center gap-2 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-sm shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-amber-500 disabled:opacity-50"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Open Email App & Prepare Message</span>
                  </button>
                  <p class="text-[11px] text-slate-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>

            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer Section -->
    <footer class="bg-slate-950 text-slate-400 text-xs border-t border-slate-800 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="space-y-3">
            <span class="font-serif text-lg font-bold text-white block">{{ title }}</span>
            <p class="text-slate-400 text-xs leading-relaxed">
              Advocates & Legal Consultants providing civil, corporate, criminal defense, and family law representation near Lahore High Court.
            </p>
          </div>

          <div>
            <span class="font-semibold text-white uppercase tracking-wider block mb-3">Quick Links</span>
            <ul class="space-y-2">
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About Firm</a></li>
              <li><a href="#practice-areas" class="hover:text-amber-400 transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-amber-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-amber-400 transition-colors">Location & Map</a></li>
            </ul>
          </div>

          <div>
            <span class="font-semibold text-white uppercase tracking-wider block mb-3">Practice Categories</span>
            <ul class="space-y-2 text-slate-400">
              <li>Civil Law Attorney</li>
              <li>Corporate Office Counsel</li>
              <li>Criminal Justice Attorney</li>
              <li>Family Law Attorney</li>
              <li>Legal Affairs Bureau</li>
            </ul>
          </div>

          <div>
            <span class="font-semibold text-white uppercase tracking-wider block mb-3">Chambers Address</span>
            <p class="leading-relaxed text-slate-400 mb-2">{{ addressString }}</p>
            <p>Phone: <a :href="`tel:${phoneTel}`" class="text-amber-400 font-bold hover:underline">{{ phone }}</a></p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p class="text-slate-500">Professional Legal Representation in Lahore, Pakistan.</p>
        </div>

      </div>
    </footer>

    <!-- Mobile Fixed Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-slate-900 border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-2xl">
      <div class="grid grid-cols-2 gap-2">
        <a 
          :href="`tel:${phoneTel}`"
          class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-lg bg-amber-500 text-slate-950 font-bold text-xs shadow-sm"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Advocate</span>
        </a>
        <a 
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-lg bg-slate-800 text-white font-medium text-xs border border-slate-700"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-amber-400" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
