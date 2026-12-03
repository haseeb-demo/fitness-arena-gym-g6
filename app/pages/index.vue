<script setup lang="ts">
import { ref, computed } from 'vue'

// --- Business Data ---
const business = {
  title: "Fitness Arena Gym G6",
  category: "Gym",
  categories: ["Gym", "Fitness center"],
  address: "Ak Center, Aabpara G 6/1 G-6, Islamabad, 44000, Pakistan",
  phone: "+92 300 1033839",
  review_count: 465,
  review_rating: 4.9,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdj5ec72Xx4blG73Hp0eUPJyPw8joypLZTnlmd-D_WcDh6to5Bos_84DZJ-niEdB7D5CXLGNNM-KckAfrr2yPZinM1QgpiaB70naZmjNronX_-6enYKXwHfbmm1Fzt5O-2DOKgz4JH1BuLI=w426-h240-k-no",
  timezone: "Asia/Karachi",
  latitude: 33.7059905,
  longitude: 73.0863581,
  link: "https://www.google.com/maps/place/Fitness+Arena+Gym+G6/@33.7059905,73.0863581,17z",
  open_hours: {
    "Monday": ["6 AM – 11 PM"],
    "Tuesday": ["6 AM – 11 PM"],
    "Wednesday": ["6 AM – 11 PM"],
    "Thursday": ["6 AM – 11 PM"],
    "Friday": ["6 AM – 11 PM"],
    "Saturday": ["6 AM – 11 PM"],
    "Sunday": ["6 – 9 PM"]
  },
  user_reviews: [
    {
      Name: "Zahra Saeed",
      Rating: 5,
      Description: "I’ve had a really wonderful experience at Fitness Arena Gym. The environment is always clean, welcoming, and motivating. The equipment is great, and the female timings make it a very comfortable place to work out. A special mention to my trainer, Fatima, and Coach Beenish who is truly amazing.",
      When: "3 weeks ago"
    },
    {
      Name: "Jeveria Abbas",
      Rating: 5,
      Description: "Really good gym with a nice environment and friendly staff. It’s especially good for elderly people because they have a physiotherapist and trainers who help make safe workout plans according to their needs. My mother really enjoys going there.",
      When: "a month ago"
    },
    {
      Name: "Sarah Khan",
      Rating: 5,
      Description: "Wonderful experience at Fitness Arena! The entire team is welcoming and supportive. Special appreciation to Dr. Sundas, Physiotherapist, for her caring attitude, expert guidance, and excellent physiotherapy services.",
      When: "a month ago"
    }
  ],
  gallery_images: [
    "https://lh3.googleusercontent.com/grass-cs/AABkmLcOZ6abovVJ2dLdbaK4huIBrU04b4j2YBsuaJ9LVtmWQDWLbtOYnQwqt1VVdo9_CLNzriAqIOe0GGisTPd7EaCrNhjssWkD33E1nAYiPefPbutEeBRN-o77jrdWXR06JCTzc8Hyp6pBdaw=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLfJSAR1D63evQy8IdYHYeiRIPKLbZRYgM1mu7zGgywngPoRP7571l5IvO1sJ9QmG6xPnLBWloj3Ly7CVlQdzf7Mn5HwtCs3MnZKxRMf35cZjqjtMsmVyeJQIE6KQDeSsKdCcOBQ3rkIpPM=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLdwRS-fN-2wMyS14-6JylKYTCLSa5Oda_PmucGBT0CbonC1INB50Pq4UOrwD1aByz2V6G3B5U2__EgO2MnBN27YXsN60XX1CKRIVch2MWLjM_ZrS49BUGSZI_1O5KAqLUEs9riIkfi1PsJ3=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLeKeZLK3hlAEhvcjJSmz19wUhHnxYTOWRrhhEMml7bvK_7f_La3h6cpZbBGnYw2AD4YTLF3sZshCcXHzsrhKuIYHv8pmEXZjD5lRrNrbpjgwQ4cfFfxf7TDu_UuF4QE-kGdzTdixHuJuNQ=k-no"
  ]
}

// --- SEO & Meta ---
useSeoMeta({
  title: `${business.title} | Premier ${business.category} in Islamabad`,
  description: `Join ${business.title}, Islamabad's top-rated ${business.category}. Featuring professional trainers, specialized physiotherapy, and dedicated ladies-only timings in a clean, modern environment.`,
  ogTitle: business.title,
  ogDescription: `Elite fitness center in G-6 Islamabad with a ${business.review_rating} star rating. Physiotherapy and ladies-only hours available.`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
})

// MANDATORY OG Image declaration
defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

// --- State & Logic ---
const isMenuOpen = ref(false)
const currentDay = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Gallery', href: '#gallery' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const services = [
  {
    title: 'Modern Equipment',
    description: 'Access to a wide variety of state-of-the-art strength and cardio equipment.',
    icon: 'i-lucide-dumbbell'
  },
  {
    title: 'Ladies Only Timings',
    description: 'Dedicated hours providing a comfortable and private space for women.',
    icon: 'i-lucide-users'
  },
  {
    title: 'Physiotherapy',
    description: 'In-house physiotherapy services led by experts for rehabilitation and safe training.',
    icon: 'i-lucide-activity'
  },
  {
    title: 'Expert Coaching',
    description: 'Knowledgeable coaches supportive of your form, technique, and fitness goals.',
    icon: 'i-lucide-award'
  }
]

const mapsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const scrollTo = (id: string) => {
  isMenuOpen.ref = false
  const element = document.querySelector(id)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2 cursor-pointer" @click="scrollTo('#home')">
          <div class="w-10 h-10 bg-blue-600 rounded-lg flex items-center justify-center">
            <UIcon name="i-lucide-dumbbell" class="w-6 h-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 hidden sm:block">Fitness Arena</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-blue-600 transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${business.phone}`" color="primary" size="lg" class="rounded-full shadow-sm">
            Join Today
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <div class="md:hidden">
          <UButton
            icon="i-lucide-menu"
            color="white"
            variant="ghost"
            @click="isMenuOpen = !isMenuOpen"
          />
        </div>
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
        <div v-if="isMenuOpen" class="md:hidden absolute w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 space-y-4">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-900">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${business.phone}`" block color="primary" size="xl">
            Call Now
          </UButton>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section id="home" class="relative pt-10 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10">
              <UBadge color="blue" variant="subtle" size="lg" class="mb-6 rounded-full px-4 py-1">
                <UIcon name="i-lucide-star" class="mr-1" />
                {{ business.review_rating }} Rating ({{ business.review_count }} Reviews)
              </UBadge>
              <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tight text-slate-900 mb-6">
                Transform Your Body at <span class="text-blue-600">Fitness Arena</span>
              </h1>
              <p class="text-xl text-slate-600 mb-10 leading-relaxed max-w-xl">
                Experience Islamabad's premier fitness center in G-6. Modern equipment, expert physiotherapy, and dedicated ladies' hours in a motivating, clean environment.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton size="xl" color="primary" :to="`tel:${business.phone}`" class="rounded-full px-8">
                  Get Started
                  <template #trailing>
                    <UIcon name="i-lucide-arrow-right" />
                  </template>
                </UButton>
                <UButton size="xl" color="white" variant="solid" :to="mapsUrl" target="_blank" class="rounded-full px-8 shadow-sm ring-1 ring-slate-200">
                  Find Our Gym
                </UButton>
              </div>
            </div>
            <div class="relative">
              <div class="absolute -top-12 -right-12 w-64 h-64 bg-blue-50 rounded-full blur-3xl opacity-60"></div>
              <div class="relative rounded-3xl overflow-hidden shadow-2xl ring-1 ring-slate-200 aspect-[4/3] lg:aspect-square">
                <img :src="business.thumbnail" :alt="business.title" class="w-full h-full object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="text-3xl font-bold text-blue-600 mb-1">4.9/5</div>
              <div class="text-sm text-slate-500 font-medium">Google Rating</div>
            </div>
            <div class="text-center p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="text-3xl font-bold text-blue-600 mb-1">460+</div>
              <div class="text-sm text-slate-500 font-medium">Success Stories</div>
            </div>
            <div class="text-center p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="text-3xl font-bold text-blue-600 mb-1">G-6/1</div>
              <div class="text-sm text-slate-500 font-medium">Prime Location</div>
            </div>
            <div class="text-center p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="text-3xl font-bold text-blue-600 mb-1">Daily</div>
              <div class="text-sm text-slate-500 font-medium">6 AM – 11 PM</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Everything You Need to Succeed</h2>
            <p class="text-lg text-slate-600">From professional-grade equipment to expert medical support, we provide a holistic approach to your fitness journey.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="group p-8 rounded-3xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-all hover:-translate-y-1">
              <div class="w-14 h-14 bg-blue-50 text-blue-600 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-blue-600 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8 leading-tight">Islamabad's Most Welcoming Fitness Community</h2>
              <div class="space-y-6 text-lg text-slate-600">
                <p>Located in the heart of G-6 at Ak Center, Fitness Arena Gym is more than just a workout space. We pride ourselves on creating a clean, modern, and non-intimidating atmosphere where everyone feels comfortable focusing on their fitness goals.</p>
                <p>What sets us apart is our specialized support. We offer dedicated ladies-only hours for privacy and comfort, and in-house physiotherapy led by Dr. Sundas to ensure safe training for all ages, including specialized programs for elderly members.</p>
                <ul class="space-y-4">
                  <li v-for="item in ['Separate Ladies Timing', 'Physiotherapist on Staff', 'Safe Elderly Workout Plans', 'Modern Strength & Cardio']" :key="item" class="flex items-center gap-3">
                    <div class="flex-shrink-0 w-6 h-6 bg-blue-100 rounded-full flex items-center justify-center text-blue-600">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <span class="text-slate-800 font-medium">{{ item }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img :src="business.gallery_images[0]" alt="Gym Area" class="rounded-2xl shadow-lg w-full h-64 object-cover" />
                <img :src="business.gallery_images[1]" alt="Equipment" class="rounded-2xl shadow-lg w-full h-48 object-cover" />
              </div>
              <div class="space-y-4 pt-8">
                <img :src="business.gallery_images[2]" alt="Training" class="rounded-2xl shadow-lg w-full h-48 object-cover" />
                <img :src="business.gallery_images[3]" alt="Facilities" class="rounded-2xl shadow-lg w-full h-64 object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Loved by the Community</h2>
              <p class="text-lg text-slate-600">Hear from our members about their experience at Fitness Arena.</p>
            </div>
            <div class="flex items-center gap-4 bg-blue-50 p-6 rounded-2xl border border-blue-100">
              <div class="text-4xl font-black text-blue-600">{{ business.review_rating }}</div>
              <div>
                <div class="flex text-yellow-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current w-5 h-5" />
                </div>
                <div class="text-sm font-semibold text-slate-700">Based on {{ business.review_count }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="review in business.user_reviews" :key="review.Name" class="p-8 rounded-3xl bg-white border border-slate-100 shadow-sm flex flex-col h-full">
              <div class="flex items-center gap-3 mb-6">
                <div class="w-12 h-12 bg-slate-100 rounded-full flex items-center justify-center font-bold text-slate-500">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="fill-current w-4 h-4" />
              </div>
              <p class="text-slate-600 leading-relaxed italic">"{{ review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="contact" class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold mb-8">Visit Us Today</h2>
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 bg-white/10 rounded-xl flex items-center justify-center flex-shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 font-medium mb-1">Our Location</div>
                    <p class="text-lg font-medium leading-snug">{{ business.address }}</p>
                    <UButton :to="mapsUrl" target="_blank" variant="link" color="blue" class="p-0 mt-2">
                      Get Directions
                    </UButton>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 bg-white/10 rounded-xl flex items-center justify-center flex-shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 font-medium mb-1">Call Us</div>
                    <a :href="`tel:${business.phone}`" class="text-2xl font-bold hover:text-blue-400 transition-colors">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <!-- Opening Hours Table -->
              <div class="mt-12 bg-white/5 rounded-3xl p-8 border border-white/10">
                <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="text-blue-400" />
                  Opening Hours
                </h3>
                <div class="space-y-3">
                  <div
                    v-for="(hours, day) in business.open_hours"
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-white/5 last:border-0"
                    :class="{ 'text-blue-400 font-bold': day === currentDay }"
                  >
                    <span>{{ day }}</span>
                    <span>{{ hours[0] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Placeholder / Contact Box -->
            <div class="relative group">
              <div class="absolute inset-0 bg-blue-600 rounded-3xl blur-2xl opacity-20 group-hover:opacity-30 transition-opacity"></div>
              <div class="relative h-full min-h-[400px] bg-slate-800 rounded-3xl overflow-hidden border border-white/10 flex flex-col">
                <div class="p-10 flex-grow">
                  <h3 class="text-2xl font-bold mb-4">Start Your Journey</h3>
                  <p class="text-slate-400 mb-8">Ready to take the first step towards a healthier you? Contact us now to learn about our memberships and specialized training packages.</p>
                  
                  <div class="grid gap-4">
                    <UButton block size="xl" color="blue" :to="`tel:${business.phone}`" class="py-4">
                      <UIcon name="i-lucide-phone-call" class="mr-2" />
                      Speak to a Trainer
                    </UButton>
                    <UButton block size="xl" color="white" variant="ghost" :to="mapsUrl" target="_blank" class="py-4 ring-1 ring-white/20">
                      View on Google Maps
                    </UButton>
                  </div>
                </div>
                <div class="bg-blue-600 p-8">
                  <div class="flex items-center gap-4">
                    <div class="bg-white/20 w-12 h-12 rounded-full flex items-center justify-center">
                      <UIcon name="i-lucide-info" class="w-6 h-6" />
                    </div>
                    <p class="text-sm font-medium">Ask about our Separate Ladies Timings and Physiotherapy consultation!</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row justify-between items-center gap-8">
          <div class="flex items-center gap-2">
            <div class="w-8 h-8 bg-blue-600 rounded flex items-center justify-center">
              <UIcon name="i-lucide-dumbbell" class="w-5 h-5 text-white" />
            </div>
            <span class="text-lg font-bold tracking-tight text-slate-900">{{ business.title }}</span>
          </div>
          
          <div class="flex gap-8">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm text-slate-500 hover:text-blue-600 transition-colors">
              {{ link.name }}
            </a>
          </div>

          <p class="text-sm text-slate-400">
            © {{ new Date().getFullYear() }} Fitness Arena Gym G6. All rights reserved.
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

body {
  @apply antialiased text-slate-900;
}
</style>
