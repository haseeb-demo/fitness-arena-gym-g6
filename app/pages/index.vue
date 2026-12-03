<script setup lang="ts">
import { computed } from 'vue'

/**
 * BUSINESS DATA SOURCE
 * Source of truth for all business information.
 */
const business = {
  "longitude": 73.0863581,
  "latitude": 33.7059905,
  "title": "Fitness Arena Gym G6",
  "category": "Gym",
  "categories": ["Gym", "Fitness center"],
  "address": "Ak Center, Aabpara G 6/1 G-6, Islamabad, 44000, Pakistan",
  "phone": "+92 300 1033839",
  "review_count": 465,
  "review_rating": 4.9,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdj5ec72Xx4blG73Hp0eUPJyPw8joypLZTnlmd-D_WcDh6to5Bos_84DZJ-niEdB7D5CXLGNNM-KckAfrr2yPZinM1QgpiaB70naZmjNronX_-6enYKXwHfbmm1Fzt5O-2DOKgz4JH1BuLI=w426-h240-k-no",
  "timezone": "Asia/Karachi",
  "open_hours": {
    "Monday": ["6 AM–11 PM"],
    "Tuesday": ["6 AM–11 PM"],
    "Wednesday": ["6 AM–11 PM"],
    "Thursday": ["6 AM–11 PM"],
    "Friday": ["6 AM–11 PM"],
    "Saturday": ["6 AM–11 PM"],
    "Sunday": ["6–9 PM"]
  },
  "user_reviews": [
    {
      "Name": "Zahra Saeed",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUHkuN9KEQvODnDJt1UIzmltyl9jRJKB0lYu6PINZy-PB_ktDmO=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I’ve had a really wonderful experience at Fitness Arena Gym. The environment is always clean, welcoming, and motivating. The equipment is great, and the female timings make it a very comfortable place to work out. A special mention to my trainer, Fatima, and Coach Beenish who is truly amazing.",
      "When": "3 weeks ago"
    },
    {
      "Name": "Jeveria Abbas",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWXSDoozRKIkLmTGDer3_-AYy-3pCBTGBmogrc2fcZiZY6o3-8=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Really good gym with a nice environment and friendly staff. The trainers are helpful and make sure you feel comfortable while working out. It’s especially good for elderly people because they have a physiotherapist and trainers who help make safe workout plans.",
      "When": "a month ago"
    },
    {
      "Name": "Sarah Khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJvKWwkD5AdZuoFTyYzjOZgRqitlU8VWgwiwbltTAkikmVNfA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Wonderful experience at Fitness Arena! The entire team is welcoming and supportive. Special appreciation to Dr. Sundas, Physiotherapist, for her caring attitude and expert guidance.",
      "When": "a month ago"
    },
    {
      "Name": "Qurrat ul Ain",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUKxkj1w2uFh-AoSmC3_5dLC5Qag62VyS-f6W1XzSXjN5PwcMlU=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "The environment is clean, modern, and well-maintained. One of the standout features is the separate ladies timing, which provides a comfortable and private space for women to work out.",
      "When": "a year ago",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcOZ6abovVJ2dLdbaK4huIBrU04b4j2YBsuaJ9LVtmWQDWLbtOYnQwqt1VVdo9_CLNzriAqIOe0GGisTPd7EaCrNhjssWkD33E1nAYiPefPbutEeBRN-o77jrdWXR06JCTzc8Hyp6pBdaw=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfJSAR1D63evQy8IdYHYeiRIPKLbZRYgM1mu7zGgywngPoRP7571l5IvO1sJ9QmG6xPnLBWloj3Ly7CVlQdzf7Mn5HwtCs3MnZKxRMf35cZjqjtMsmVyeJQIE6KQDeSsKdCcOBQ3rkIpPM=k-no"
      ]
    }
  ],
  "link": "https://www.google.com/maps/place/Fitness+Arena+Gym+G6/data=!4m7!3m6!1s0x38dfbf943cfa30d1:0x779eb66cef5149ae!8m2!3d33.7059905!4d73.0863581"
}

/**
 * SEO & METADATA
 */
useSeoMeta({
  title: `${business.title} | Premium Fitness Center in Islamabad`,
  description: `Join ${business.title}, the top-rated ${business.category} in Islamabad. Featuring modern equipment, expert trainers, separate ladies timings, and professional physiotherapy services.`,
  ogTitle: business.title,
  ogDescription: `Elite fitness environment in G-6, Islamabad. 4.9 rating with expert coaching and physiotherapist support.`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
})

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

/**
 * COMPUTED PROPERTIES & HELPERS
 */
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' }
]

const galleryImages = computed(() => {
  const imgs = []
  if (business.thumbnail) imgs.push(business.thumbnail)
  business.user_reviews.forEach(review => {
    if (review.Images) imgs.push(...review.Images)
  })
  return imgs.slice(0, 6)
})

const services = [
  {
    title: 'Strength & Cardio',
    description: 'Modern, well-maintained equipment for comprehensive strength training and cardiovascular health.',
    icon: 'i-lucide-dumbbell'
  },
  {
    title: 'Ladies Timings',
    description: 'Exclusive separate timings for women, providing a private and comfortable workout environment.',
    icon: 'i-lucide-users-round'
  },
  {
    title: 'Physiotherapy',
    description: 'Expert guidance from on-site physiotherapists to ensure safe and effective workout plans.',
    icon: 'i-lucide-stethoscope'
  },
  {
    title: 'Personal Coaching',
    description: 'Dedicated trainers like Coach Beenish and Fatima provide support, form correction, and motivation.',
    icon: 'i-lucide-user-check'
  }
]

const getDirectionsUrl = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`

const isMobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 selection:text-blue-700 font-sans">
    
    <!-- NAVIGATION -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <UContainer>
        <div class="flex items-center justify-between h-16 md:h-20">
          <NuxtLink to="/" class="flex items-center gap-2 group">
            <div class="w-10 h-10 bg-blue-600 rounded-lg flex items-center justify-center text-white group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-zap" class="w-6 h-6" />
            </div>
            <span class="font-bold text-xl tracking-tight">{{ business.title }}</span>
          </NuxtLink>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <NuxtLink 
              v-for="link in navLinks" 
              :key="link.to" 
              :to="link.to"
              class="text-sm font-medium text-slate-600 hover:text-blue-600 transition-colors"
            >
              {{ link.label }}
            </NuxtLink>
            <UButton 
              :to="`tel:${business.phone}`"
              color="blue" 
              size="lg" 
              class="rounded-full px-6 font-semibold shadow-sm hover:shadow-md"
            >
              Join Now
            </UButton>
          </nav>

          <!-- Mobile Menu Toggle -->
          <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden p-2 text-slate-600">
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>
      </UContainer>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <NuxtLink 
              v-for="link in navLinks" 
              :key="link.to" 
              :to="link.to"
              @click="isMobileMenuOpen = false"
              class="text-lg font-medium px-4 py-2 rounded-lg hover:bg-slate-50"
            >
              {{ link.label }}
            </NuxtLink>
            <UButton 
              :to="`tel:${business.phone}`"
              block 
              color="blue" 
              size="xl" 
              class="mt-2 rounded-xl"
            >
              Call to Join
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- HERO SECTION -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="absolute top-0 right-0 -translate-y-1/4 translate-x-1/4 w-[600px] h-[600px] bg-blue-50/50 rounded-full blur-3xl -z-10"></div>
        <UContainer>
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 border border-blue-100 text-blue-700 text-xs font-bold uppercase tracking-wider mb-6">
                <UIcon name="i-lucide-map-pin" class="w-3.5 h-3.5" />
                G-6 Islamabad
              </div>
              <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-slate-900 tracking-tight leading-[1.1] mb-6">
                Transform Your <span class="text-blue-600">Body & Mind</span>
              </h1>
              <p class="text-lg md:text-xl text-slate-600 leading-relaxed mb-8">
                Welcome to {{ business.title }}, Islamabad's premier fitness destination. Experience a clean, motivating environment with world-class equipment and expert coaching tailored to your goals.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 mb-10">
                <UButton 
                  :to="`tel:${business.phone}`"
                  size="xl" 
                  color="blue" 
                  class="rounded-full px-8 py-4 font-bold text-lg shadow-lg shadow-blue-200"
                >
                  Start Your Journey
                </UButton>
                <UButton 
                  to="#services"
                  size="xl" 
                  variant="ghost" 
                  color="slate" 
                  class="rounded-full px-8 py-4 font-bold text-lg"
                >
                  Explore Services
                </UButton>
              </div>

              <div class="flex items-center gap-6">
                <div class="flex items-center gap-2">
                  <div class="flex">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 text-amber-400 fill-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900">{{ business.review_rating }}</span>
                </div>
                <div class="h-6 w-px bg-slate-200"></div>
                <div class="text-sm text-slate-500">
                  <span class="font-semibold text-slate-900">{{ business.review_count }}+</span> Happy Members
                </div>
              </div>
            </div>

            <div class="relative group lg:ml-auto">
              <div class="absolute -inset-4 bg-blue-100 rounded-[2.5rem] rotate-2 scale-95 opacity-50 group-hover:rotate-1 transition-transform"></div>
              <div class="relative aspect-[4/3] w-full max-w-lg rounded-[2rem] overflow-hidden shadow-2xl border-4 border-white">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="w-full h-full object-cover transform transition duration-700 group-hover:scale-110"
                />
              </div>
              <div class="absolute bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-slate-50 max-w-[200px] hidden sm:block">
                <div class="flex items-center gap-3 mb-2">
                  <div class="w-8 h-8 rounded-full bg-emerald-100 flex items-center justify-center text-emerald-600">
                    <UIcon name="i-lucide-check-circle-2" class="w-5 h-5" />
                  </div>
                  <span class="font-bold text-sm">Ladies Timings</span>
                </div>
                <p class="text-xs text-slate-500">Safe, private & comfortable space for women.</p>
              </div>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- HIGHLIGHTS / STATS -->
      <section id="about" class="py-16 bg-slate-50">
        <UContainer>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="stat in [
              { label: 'Google Rating', value: business.review_rating, sub: 'Out of 5.0' },
              { label: 'Reviews', value: business.review_count + '+', sub: 'Verified members' },
              { label: 'Equipment', value: 'Modern', sub: 'High-quality brands' },
              { label: 'Atmosphere', value: 'Clean', sub: 'Hygienic workspace' }
            ]" :key="stat.label" class="text-center p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="text-2xl md:text-3xl font-black text-blue-600 mb-1">{{ stat.value }}</div>
              <div class="text-sm font-bold text-slate-900 mb-1">{{ stat.label }}</div>
              <div class="text-xs text-slate-400 font-medium">{{ stat.sub }}</div>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-20 md:py-32">
        <UContainer>
          <div class="text-center max-w-3xl mx-auto mb-16 md:mb-24">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-6">Expert Services for Every Goal</h2>
            <p class="text-lg text-slate-600">Whether you're looking for intense training, recovery, or a private workout space, we have the facilities and team to support your fitness journey.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="group p-8 rounded-3xl bg-white border border-slate-100 shadow-sm hover:shadow-xl hover:border-blue-100 transition-all duration-300"
            >
              <div class="w-14 h-14 bg-blue-50 rounded-2xl flex items-center justify-center text-blue-600 mb-6 group-hover:scale-110 group-hover:bg-blue-600 group-hover:text-white transition-all">
                <UIcon :name="service.icon" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-500 leading-relaxed text-sm">
                {{ service.description }}
              </p>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- WHY CHOOSE US (Two Column) -->
      <section class="py-20 bg-slate-900 text-white overflow-hidden rounded-[2.5rem] md:rounded-[4rem] mx-4 md:mx-8">
        <UContainer>
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative grid grid-cols-2 gap-4">
              <div v-for="(img, idx) in galleryImages.slice(0, 4)" :key="idx" 
                class="aspect-square rounded-2xl overflow-hidden"
                :class="idx % 2 === 1 ? 'translate-y-8' : ''"
              >
                <img :src="img" :alt="`Gym facility ${idx}`" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-500" />
              </div>
            </div>
            <div>
              <h2 class="text-3xl md:text-5xl font-black mb-8 leading-tight">Professional Environment, <span class="text-blue-500">Real Results.</span></h2>
              <div class="space-y-8">
                <div v-for="item in [
                  { t: 'Qualified Physiotherapists', d: 'Get professional advice for safe training and elderly-friendly workout plans.' },
                  { t: 'Clean & Modern Facilities', d: 'Our gym is meticulously maintained for hygiene and comfort.' },
                  { t: 'Supportive Community', d: 'A friendly and non-intimidating atmosphere for all fitness levels.' }
                ]" :key="item.t" class="flex gap-4">
                  <div class="flex-shrink-0 w-6 h-6 rounded-full bg-blue-500 flex items-center justify-center mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-white" />
                  </div>
                  <div>
                    <h4 class="font-bold text-xl mb-2">{{ item.t }}</h4>
                    <p class="text-slate-400">{{ item.d }}</p>
                  </div>
                </div>
              </div>
              <UButton 
                :to="`tel:${business.phone}`"
                size="xl" 
                color="blue" 
                class="mt-12 rounded-full px-8 py-4 font-bold"
              >
                Visit Us Today
              </UButton>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" class="py-20 md:py-32">
        <UContainer>
          <div class="flex flex-col md:flex-row items-end justify-between gap-6 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-6">What Our Members Say</h2>
              <p class="text-lg text-slate-600">Don't just take our word for it. Join hundreds of satisfied fitness enthusiasts in Islamabad.</p>
            </div>
            <div class="hidden md:flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-full border border-slate-100">
              <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-400 fill-amber-400" />
              <span class="font-black text-slate-900">{{ business.review_rating }}</span>
              <span class="text-slate-400 text-sm font-medium">({{ business.review_count }} reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <UCard 
              v-for="review in business.user_reviews" 
              :key="review.Name"
              class="border-slate-100 shadow-sm hover:shadow-md transition-shadow rounded-2xl"
              :ui="{ body: { padding: 'p-8' } }"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name }}</h4>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                  class="w-4 h-4" 
                  :class="i <= review.Rating ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" 
                />
              </div>
              <p class="text-slate-600 italic text-sm leading-relaxed">
                "{{ review.Description }}"
              </p>
            </UCard>
          </div>
        </UContainer>
      </section>

      <!-- HOURS & LOCATION -->
      <section id="location" class="py-20 md:py-32 bg-slate-50">
        <UContainer>
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-24">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-black text-slate-900 mb-8">Opening Hours</h2>
              <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden shadow-sm">
                <div v-for="(hours, day) in business.open_hours" :key="day" 
                  class="flex items-center justify-between px-8 py-4 border-b border-slate-50 last:border-0"
                >
                  <span class="font-bold text-slate-700">{{ day }}</span>
                  <span class="text-slate-500 font-medium">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                </div>
              </div>
              <div class="mt-8 p-6 bg-blue-600 rounded-3xl text-white">
                <div class="flex items-center gap-4 mb-2">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  <span class="text-sm font-bold uppercase tracking-widest opacity-80">Questions? Call Us</span>
                </div>
                <a :href="`tel:${business.phone}`" class="text-2xl font-black hover:underline decoration-blue-300 underline-offset-4">
                  {{ business.phone }}
                </a>
              </div>
            </div>

            <!-- Location -->
            <div>
              <h2 class="text-3xl font-black text-slate-900 mb-8">Find Us</h2>
              <p class="text-lg text-slate-600 mb-8">
                Located in the heart of Islamabad, G-6/1. Stop by for a tour and meet our expert coaching staff.
              </p>
              
              <div class="flex items-start gap-4 mb-8">
                <div class="p-3 bg-blue-100 text-blue-600 rounded-xl">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 mb-1">Our Address</h4>
                  <address class="not-italic text-slate-500 leading-relaxed">
                    {{ business.address }}
                  </address>
                </div>
              </div>

              <div class="rounded-3xl overflow-hidden aspect-video bg-slate-200 shadow-inner relative group border-4 border-white">
                <div class="absolute inset-0 bg-slate-900/10 group-hover:bg-transparent transition-colors z-10 pointer-events-none"></div>
                <!-- Placeholder for actual map link visualization -->
                <div class="w-full h-full flex flex-col items-center justify-center bg-slate-100 text-center p-8">
                  <UIcon name="i-lucide-navigation" class="w-12 h-12 text-blue-600 mb-4 animate-bounce" />
                  <p class="font-bold text-slate-900 mb-4">View interactive map for exact location</p>
                  <UButton 
                    :to="getDirectionsUrl"
                    target="_blank"
                    size="lg" 
                    color="blue" 
                    class="rounded-full shadow-lg"
                  >
                    Get Directions
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- FINAL CTA -->
      <section class="py-20 md:py-32 text-center">
        <UContainer>
          <div class="max-w-3xl mx-auto px-8 py-16 bg-blue-50 rounded-[3rem] border border-blue-100">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-6">Ready to Level Up?</h2>
            <p class="text-xl text-slate-600 mb-10">Join Fitness Arena Gym G6 today and become the best version of yourself.</p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
              <UButton 
                :to="`tel:${business.phone}`"
                size="xl" 
                color="blue" 
                class="rounded-full px-12 py-4 font-bold text-lg shadow-xl shadow-blue-200"
              >
                Call Now to Join
              </UButton>
            </div>
          </div>
        </UContainer>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-slate-100 pt-20 pb-10">
      <UContainer>
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-1">
            <NuxtLink to="/" class="flex items-center gap-2 mb-6">
              <div class="w-8 h-8 bg-blue-600 rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-zap" class="w-5 h-5" />
              </div>
              <span class="font-bold text-xl tracking-tight">{{ business.title }}</span>
            </NuxtLink>
            <p class="text-slate-500 text-sm leading-relaxed mb-6">
              Islamabad's premium fitness destination. Clean facilities, modern equipment, and professional trainers in G-6.
            </p>
            <div class="flex items-center gap-4">
              <NuxtLink v-for="icon in ['i-lucide-facebook', 'i-lucide-instagram', 'i-lucide-twitter']" :key="icon" 
                to="#" class="w-10 h-10 rounded-full border border-slate-200 flex items-center justify-center text-slate-400 hover:border-blue-600 hover:text-blue-600 transition-all">
                <UIcon :name="icon" class="w-5 h-5" />
              </NuxtLink>
            </div>
          </div>

          <div>
            <h5 class="font-bold text-slate-900 mb-6">Explore</h5>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <NuxtLink :to="link.to" class="text-slate-500 hover:text-blue-600 text-sm transition-colors">{{ link.label }}</NuxtLink>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="font-bold text-slate-900 mb-6">Contact</h5>
            <ul class="space-y-4 text-sm text-slate-500">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-slate-300 mt-0.5" />
                <span>{{ business.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="w-5 h-5 text-slate-300" />
                <a :href="`tel:${business.phone}`" class="hover:text-blue-600">{{ business.phone }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="font-bold text-slate-900 mb-6">Current Status</h5>
            <div class="p-4 bg-slate-50 rounded-2xl border border-slate-100">
              <div class="flex items-center gap-2 text-emerald-600 font-bold text-sm mb-2">
                <div class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></div>
                Active & Open
              </div>
              <p class="text-xs text-slate-400 leading-relaxed">
                Standard hours: 6 AM – 11 PM. Visit us for a walkthrough.
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-50 flex flex-col md:flex-row justify-between items-center gap-4 text-xs font-medium text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <NuxtLink to="#" class="hover:text-slate-600">Privacy Policy</NuxtLink>
            <NuxtLink to="#" class="hover:text-slate-600">Terms of Service</NuxtLink>
          </div>
        </div>
      </UContainer>
    </footer>

  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom shadow for white surfaces */
.shadow-sm {
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);
}

.shadow-md {
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
}

.shadow-xl {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.05), 0 10px 10px -5px rgba(0, 0, 0, 0.02);
}
</style>
