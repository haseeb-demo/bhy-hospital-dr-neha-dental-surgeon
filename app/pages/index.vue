<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "BHY Hospital - Dr. Neha, Dental Surgeon",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Delhi Colony, off Khaliq-uz-Zaman Road, Block 8 Clifton, Karachi, 75600, Pakistan",
  complete_address: {
    borough: "Block 8 Clifton",
    street: "Delhi Colony, off Khaliq-uz-Zaman Road",
    city: "Karachi",
    postal_code: "75600",
    state: "",
    country: "PK"
  },
  phone: "+92 332 8013093",
  latitude: 24.832183399999998,
  longitude: 67.04099529999999,
  timezone: "Asia/Karachi",
  review_count: 9,
  review_rating: 4.8,
  reviews_per_rating: { "1": 0, "2": 0, "3": 1, "4": 0, "5": 8 },
  open_hours: {
    Monday: ["10 AM–1 PM"],
    Tuesday: ["10 AM–1 PM"],
    Wednesday: ["10 AM–1 PM"],
    Thursday: ["10 AM–1 PM"],
    Friday: ["10 AM–1 PM"],
    Saturday: ["10 AM–1 PM"],
    Sunday: ["7–9 PM"]
  },
  user_reviews: [
    {
      Name: "Barira Asif",
      Rating: 5,
      Description: "I had a great experience with my recent scaling and polishing appointment with Dr Neha! She was incredibly kind and made sure I felt comfortable throughout the procedure. Everything was hygienic and handled very professionally.",
      published_at: "2025-07-10T15:44:06.468616Z"
    },
    {
      Name: "Yusra Asif",
      Rating: 5,
      Description: "I had my root canal done by Dr. Neha at BHY Hospital, and it was a smooth, completely painless experience. She is very patient, highly professional, and made sure I was comfortable throughout the procedure.",
      published_at: "2025-08-09T08:45:15.144527Z"
    },
    {
      Name: "Muhammad Junaid Ashraf",
      Rating: 5,
      Description: "I had a complicated tooth extraction case but Dr. Neha handled it very well. I strongly recommend her and will definitely visit her again.",
      published_at: "2025-07-12T19:13:23.672265Z"
    }
  ]
})

useSeoMeta({
  title: 'BHY Hospital - Dr. Neha, Dental Surgeon | Dental clinic in Karachi',
  description: 'Expert dental care in Block 8 Clifton, Karachi. Professional treatments including root canals, extractions, and cleaning by Dr. Neha.',
  ogTitle: 'BHY Hospital - Dr. Neha, Dental Surgeon',
  ogDescription: 'Expert dental care in Block 8 Clifton, Karachi. Professional treatments by Dr. Neha.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'BHY Hospital - Dr. Neha, Dental Surgeon',
  twitterDescription: 'Expert dental care in Block 8 Clifton, Karachi.'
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

useSchemaOrg([
  defineLocalBusiness({
    name: 'BHY Hospital - Dr. Neha, Dental Surgeon',
    image: '',
    telephone: '+92 332 8013093',
    address: {
      streetAddress: 'Delhi Colony, off Khaliq-uz-Zaman Road, Block 8 Clifton',
      addressLocality: 'Karachi',
      postalCode: '75600',
      addressCountry: 'PK'
    },
    geo: {
      latitude: 24.832183399999998,
      longitude: 67.04099529999999
    },
    priceRange: '$$'
  }),
  defineWebPage({
    name: 'BHY Hospital - Dr. Neha, Dental Surgeon'
  }),
  defineWebSite({
    name: 'BHY Hospital - Dr. Neha, Dental Surgeon'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()] || null
})

// Contact Form State
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'success'>('idle')

function handleFormSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    return
  }

  const recipient = 'appointment@bhyhospital.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${formPhone.value.trim() || 'Not provided'}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

const servicesList = [
  {
    title: 'Scaling & Polishing',
    desc: 'Professional hygienic cleaning to remove plaque and tartar, keeping your teeth sparkling and gums healthy.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Root Canal Treatment',
    desc: 'Smooth, painless procedures designed to save infected teeth and eliminate persistent pain with expert care.',
    icon: 'i-lucide-activity'
  },
  {
    title: 'Tooth Extractions',
    desc: 'Skilful and safe extractions for damaged or complicated cases, ensuring your comfort throughout.',
    icon: 'i-lucide-shield-plus'
  },
  {
    title: 'General Dental Consultations',
    desc: 'Comprehensive check-ups and personalized preventive dental care plans for the entire family.',
    icon: 'i-lucide-stethoscope'
  }
]

const whyChooseUs = [
  {
    title: 'Patient-First Comfort',
    desc: 'Reviewers consistently highlight Dr. Neha’s gentle approach and dedication to making patients feel completely at ease.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Strict Hygiene Standards',
    desc: 'Every procedure is performed in a rigorously sanitized, professional clinical environment adhering to high safety protocols.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Painless Procedures',
    desc: 'Advanced techniques ensure that complex treatments like root canals and extractions are smooth and comfortable.',
    icon: 'i-lucide-smile'
  }
]

const faqs = [
  {
    q: 'What are the clinic opening hours?',
    a: 'Dr. Neha is available Monday through Saturday from 10 AM to 1 PM, and on Sunday evenings from 7 PM to 9 PM.'
  },
  {
    q: 'How can I book an appointment?',
    a: 'You can easily reach out by calling +92 332 8013093 or by sending an enquiry using our contact form.'
  },
  {
    q: 'Where is the clinic located?',
    a: 'BHY Hospital is located in Delhi Colony, off Khaliq-uz-Zaman Road, Block 8 Clifton, Karachi, 75600, Pakistan.'
  },
  {
    q: 'What dental services are offered?',
    a: 'Services include professional scaling and polishing, painless root canal treatments, tooth extractions, and general consultations.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-zinc-900 font-semibold tracking-tight text-lg">
          <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold">B</span>
          <span>BHY Hospital <span class="text-zinc-400 font-normal text-sm hidden sm:inline">| Dr. Neha</span></span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours & Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${b.phone}`" class="text-xs font-medium text-zinc-500 hover:text-teal-700 flex items-center gap-1.5">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-4 py-2 rounded-lg text-sm font-medium shadow-xs transition-all">
            Book Consultation
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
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
        <a
          href="#about"
          class="block py-2 text-zinc-700 font-medium hover:text-teal-700"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-zinc-700 font-medium hover:text-teal-700"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block py-2 text-zinc-700 font-medium hover:text-teal-700"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-zinc-700 font-medium hover:text-teal-700"
          @click="mobileMenuOpen = false"
        >
          Hours & Location
        </a>
        <a
          href="#faq"
          class="block py-2 text-zinc-700 font-medium hover:text-teal-700"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-medium text-zinc-700">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton
            to="#contact"
            block
            class="bg-(--brand) hover:bg-(--brand-dark) text-white py-2 rounded-lg text-sm font-medium"
            @click="mobileMenuOpen = false"
          >
            Book Consultation
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-20 lg:pt-24 lg:pb-32 overflow-hidden bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100/80 text-teal-900 text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" />
                <span>{{ b.review_rating }} out of 5 rating ({{ b.review_count }} patient reviews)</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                Professional Dental Care with <span class="text-(--brand)">Dr. Neha</span>
              </h1>
              
              <p class="text-lg text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience gentle, comfortable, and hygienic dental treatments at BHY Hospital in Block 8 Clifton, Karachi. Specializing in preventive care, root canals, and advanced extractions.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton
                  to="#contact"
                  class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-3.5 rounded-xl font-medium shadow-sm transition-all text-base"
                >
                  Book an Appointment
                </UButton>
                <UButton
                  :to="`tel:${b.phone}`"
                  color="neutral"
                  variant="outline"
                  class="w-full sm:w-auto border-zinc-300 hover:bg-zinc-50 text-zinc-800 px-6 py-3.5 rounded-xl font-medium text-base"
                >
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                  Call Directly
                </UButton>
              </div>

              <!-- Quick Highlights Bar -->
              <div class="pt-8 border-t border-zinc-200/60 grid grid-cols-3 gap-4 text-left">
                <div>
                  <div class="text-2xl font-bold text-zinc-900">5.0</div>
                  <div class="text-xs text-zinc-500 font-medium">Patient Satisfaction</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-zinc-900">Painless</div>
                  <div class="text-xs text-zinc-500 font-medium">Specialized Care</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-zinc-900">100%</div>
                  <div class="text-xs text-zinc-500 font-medium">Hygienic Practice</div>
                </div>
              </div>
            </div>

            <!-- Hero Visual / Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-teal-200/50 to-teal-50 rounded-3xl -z-10 blur-xl"></div>
                <div class="bg-white border border-zinc-200/80 rounded-2xl shadow-xl p-6 sm:p-8 space-y-6">
                  <div class="flex items-center justify-between pb-4 border-b border-zinc-100">
                    <div class="flex items-center gap-3">
                      <div class="size-12 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-lg">
                        DN
                      </div>
                      <div>
                        <div class="font-semibold text-zinc-900">Dr. Neha</div>
                        <div class="text-xs text-zinc-500">Dental Surgeon</div>
                      </div>
                    </div>
                    <UBadge color="success" variant="subtle" class="bg-teal-50 text-teal-700 border-teal-200">
                      Verified Specialist
                    </UBadge>
                  </div>

                  <div class="space-y-4 text-sm text-zinc-600">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <div class="font-medium text-zinc-900">Location</div>
                        <div class="text-xs text-zinc-500">{{ b.complete_address?.borough || 'Clifton' }}, {{ b.complete_address?.city || 'Karachi' }}</div>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <div class="font-medium text-zinc-900">Consultation Hours</div>
                        <div class="text-xs text-zinc-500">Mon–Sat: 10 AM–1 PM | Sun: 7 PM–9 PM</div>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-shield-check" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <div class="font-medium text-zinc-900">Hygiene & Safety</div>
                        <div class="text-xs text-zinc-500">Sterilized equipment & pristine clinic environment</div>
                      </div>
                    </div>
                  </div>

                  <div class="pt-2">
                    <UButton to="#contact" block class="bg-zinc-900 hover:bg-zinc-800 text-white py-3 rounded-xl font-medium text-sm">
                      Schedule a Visit
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wider uppercase">
                About the Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated to Gentle and Expert Dental Health
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Practicing at BHY Hospital in Karachi, Dr. Neha provides compassionate, thorough dental care tailored to each patient's individual comfort. Whether you require routine scaling and polishing, painless root canal therapy, or a complex extraction, every procedure is handled with meticulous attention to hygiene and professional standards.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-center gap-3 text-sm text-zinc-700">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Patient-centered approach ensuring absolute comfort during procedures.</span>
                </div>
                <div class="flex items-center gap-3 text-sm text-zinc-700">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Strict clinical hygiene standards and fully sterilized instrumentation.</span>
                </div>
                <div class="flex items-center gap-3 text-sm text-zinc-700">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Highly rated by patients across Karachi for painless treatments and reliable results.</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="bg-teal-50/60 p-6 rounded-2xl border border-teal-100/60">
                    <div class="text-3xl font-bold text-teal-900 mb-1">4.8★</div>
                    <div class="text-xs text-teal-800 font-medium">Overall patient rating across verified Google reviews.</div>
                  </div>
                  <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200/60">
                    <div class="text-3xl font-bold text-zinc-900 mb-1">Block 8</div>
                    <div class="text-xs text-zinc-500 font-medium">Conveniently situated in Clifton, Karachi.</div>
                  </div>
                </div>
                <div class="space-y-4 pt-6">
                  <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200/60">
                    <div class="text-3xl font-bold text-zinc-900 mb-1">Flexible</div>
                    <div class="text-xs text-zinc-500 font-medium">Morning sessions and Sunday evening hours available.</div>
                  </div>
                  <div class="bg-teal-900 text-white p-6 rounded-2xl">
                    <div class="text-3xl font-bold text-teal-200 mb-1">100%</div>
                    <div class="text-xs text-teal-100 font-medium">Professional dedication to dental wellness.</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-zinc-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-900 text-xs font-semibold tracking-wider uppercase">
              Expertise & Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-zinc-600 text-sm sm:text-base">
              Professional dental surgical care and preventive treatments provided with precision and gentle care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="(service, index) in servicesList"
              :key="index"
              class="bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-lg font-semibold text-zinc-900">{{ service.title }}</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">{{ service.desc }}</p>
              </div>
              <div class="pt-6 border-t border-zinc-100 mt-6">
                <a href="#contact" class="inline-flex items-center text-xs font-semibold text-teal-700 hover:text-teal-900">
                  <span>Enquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wider uppercase">
              Why Patients Trust Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Your Comfort Is Our Priority
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(item, idx) in whyChooseUs" :key="idx" class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-4">
              <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center">
                <UIcon :name="item.icon" class="size-5" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">{{ item.title }}</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">{{ item.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready for a Healthier, Brighter Smile?
          </h2>
          <p class="text-teal-100 max-w-xl mx-auto text-sm sm:text-base">
            Book your consultation with Dr. Neha at BHY Hospital, Clifton, Karachi today.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4 pt-2">
            <UButton to="#contact" class="bg-white hover:bg-zinc-100 text-teal-900 font-medium px-6 py-3 rounded-xl text-base">
              Schedule Appointment
            </UButton>
            <UButton :to="`tel:${b.phone}`" color="neutral" variant="outline" class="border-teal-700 text-white hover:bg-teal-800 font-medium px-6 py-3 rounded-xl text-base">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-zinc-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-900 text-xs font-semibold tracking-wider uppercase">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 text-sm text-zinc-600">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
              </div>
              <span class="font-bold text-zinc-900">{{ b.review_rating }}</span>
              <span>({{ b.review_count }} verified reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="(rev, idx) in (b.user_reviews || [])"
              :key="idx"
              class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-500" />
                  </div>
                  <span class="text-xs text-zinc-400">Google Review</span>
                </div>
                <p class="text-zinc-700 text-sm italic leading-relaxed">
                  "{{ rev.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-100">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-semibold flex items-center justify-center text-sm">
                  {{ rev.Name ? rev.Name.charAt(0) : 'P' }}
                </div>
                <div>
                  <div class="font-semibold text-sm text-zinc-900">{{ rev.Name || 'Patient' }}</div>
                  <div class="text-xs text-zinc-500">Verified Patient</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location Section -->
      <section id="hours" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wider uppercase">
                Timing & Schedule
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">
                Opening Hours
              </h2>
              <p class="text-sm text-zinc-600">
                Dr. Neha is available during the following hours. Please call ahead to confirm your slot.
              </p>

              <div class="bg-zinc-50 border border-zinc-200/80 rounded-2xl overflow-hidden divide-y divide-zinc-100">
                <div
                  v-for="(hoursList, day) in b.open_hours"
                  :key="day"
                  class="px-6 py-4 flex items-center justify-between text-sm"
                  :class="{'bg-teal-50/50 font-medium text-teal-900': todayName === day}"
                >
                  <span class="text-zinc-800 flex items-center gap-2">
                    {{ day }}
                    <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-100 text-teal-800 font-normal">Today</span>
                  </span>
                  <span class="text-zinc-600">
                    {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Location & Map -->
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wider uppercase">
                Find Us
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">
                Clinic Location
              </h2>
              <p class="text-sm text-zinc-600">
                {{ b.address }}
              </p>

              <div class="rounded-2xl overflow-hidden border border-zinc-200/80 h-72 bg-zinc-100 relative">
                <iframe
                  v-if="b.latitude && b.longitude"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Clinic location map"
                ></iframe>
                <div v-else class="flex items-center justify-center h-full text-zinc-400 text-sm">
                  Map coordinates available upon inquiry.
                </div>
              </div>

              <div>
                <a
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.address)}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center text-sm font-semibold text-teal-700 hover:text-teal-900"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4 ml-1.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-zinc-50 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-900 text-xs font-semibold tracking-wider uppercase">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqs"
              :key="idx"
              class="group bg-white border border-zinc-200/80 rounded-xl p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base">
                <span>{{ faq.q }}</span>
                <span class="ml-6 shrink-0 size-8 rounded-full bg-zinc-100 flex items-center justify-center text-zinc-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed pt-3 border-t border-zinc-100">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wider uppercase">
                Get in Touch
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">
                Contact Dr. Neha's Clinic
              </h2>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Have questions or want to schedule an appointment? Reach out via phone or send a direct message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-zinc-400 uppercase tracking-wider">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-base font-semibold text-zinc-900 hover:text-teal-700">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-zinc-400 uppercase tracking-wider">Location</div>
                    <div class="text-sm font-semibold text-zinc-900">{{ b.address }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-zinc-400 uppercase tracking-wider">Hours</div>
                    <div class="text-sm font-semibold text-zinc-900">Mon–Sat: 10 AM–1 PM | Sun: 7 PM–9 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-zinc-50 border border-zinc-200/80 rounded-2xl p-6 sm:p-8">
                <form class="space-y-4" @submit.prevent="handleFormSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input id="website" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                      <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-zinc-700">Full Name *</label>
                      <input
                        id="name"
                        v-model="formName"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Your name"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                      />
                    </div>
                    <div class="space-y-1.5">
                      <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-zinc-700">Email Address *</label>
                      <input
                        id="email"
                        v-model="formEmail"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-zinc-700">Phone Number (Optional)</label>
                    <input
                      id="phone"
                      v-model="formPhone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-zinc-700">Message / Inquiry *</label>
                    <textarea
                      id="message"
                      v-model="formMessage"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Tell us about your dental needs..."
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                    ></textarea>
                  </div>

                  <div class="pt-2">
                    <button
                      type="submit"
                      class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 px-6 rounded-xl text-sm transition-all shadow-sm cursor-pointer"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-zinc-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-900 text-sm" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at <a :href="`tel:${b.phone}`" class="underline font-semibold">{{ b.phone }}</a>.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <div class="text-lg font-bold tracking-tight">BHY Hospital - Dr. Neha, Dental Surgeon</div>
            <p class="text-sm text-zinc-400 max-w-md leading-relaxed">
              Professional dental care and surgical treatments in Block 8 Clifton, Karachi. Dedicated to patient comfort, rigorous hygiene, and healthy smiles.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Quick Links</div>
            <ul class="space-y-2 text-sm text-zinc-300">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Contact</div>
            <div class="space-y-2 text-sm text-zinc-300">
              <div>{{ b.phone }}</div>
              <div>{{ b.address }}</div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} BHY Hospital - Dr. Neha, Dental Surgeon. All rights reserved.</div>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-zinc-400">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <UButton
        :to="`tel:${b.phone}`"
        color="neutral"
        variant="outline"
        block
        class="flex-1 border-zinc-300 text-zinc-900 font-medium py-2.5 rounded-xl text-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-1.5 text-(--brand)" />
        Call Now
      </UButton>
      <UButton
        to="#contact"
        block
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-2.5 rounded-xl text-sm"
      >
        Book Visit
      </UButton>
    </div>
  </div>
</template>
