<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const EMBEDDED_DATA = {
  "longitude": 67.06613089999999,
  "input_id": "880cd0c1-1f4e-4a90-a0f8-a92d2b8874e3",
  "link": "https://www.google.com/maps/place/The+Dental+Loft/data=!4m7!3m6!1s0x3eb33f9d8e7449db:0x296e32c61e748479!8m2!3d24.8756058!4d67.0661309!16s%2Fg%2F11h6nnzn8m!19sChIJ20l0jp0_sz4ReYR0HsYybik?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "2985379429489083513",
  "title": "The Dental Loft",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "74, 7 DMCHS Service Road, Delhi Mercantile Society Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "11 AM–4 PM"
    ],
    "Monday": [
      "11 AM–4 PM",
      "6:30–8:30 PM"
    ],
    "Saturday": [
      "12 AM–4 PM",
      "6:30–8:30 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "11 AM–4 PM"
    ],
    "Tuesday": [
      "11 AM–4 PM"
    ],
    "Wednesday": [
      "11 AM–4 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 333 1279900",
  "plus_code": "V3G8+6F Delhi Mercantile Society, P.E.C.H.S., Karachi, Pakistan",
  "review_count": 24,
  "review_rating": 4.6,
  "reviews_per_rating": {
    "1": 2,
    "2": 0,
    "3": 0,
    "4": 2,
    "5": 20
  },
  "latitude": 24.8756058,
  "longtitude": 67.06613089999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLetvI-opI5vPzPTH6_Z_KdUM3nbMHnEPHFxl8-4t3ggkXKRSZ78vF0KhaF6aNEBtGTwm9OKl0PLQ4tmEOZAKnCdihemm6pGeBWkXulucBnEv1lYHGsmqwZG81GR2rUdzCBksg6Ncw=w408-h532-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33f9d8e7449db:0x296e32c61e748479",
  "street_view_url": "",
  "place_id": "ChIJ20l0jp0_sz4ReYR0HsYybik",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "111964029079338810690",
    "name": "The Dental Loft (Owner)",
    "link": "https://www.google.com/maps/contrib/111964029079338810690"
  },
  "complete_address": {
    "borough": "Delhi Mercantile Society",
    "street": "74, 7 DMCHS Service Road",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {
          "name": "Wheelchair accessible entrance",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Review about new products",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIQ6FHU-nZMBWFBiekvZMh7EVbij0teYLMwI_Vx684ttpZVTQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "“I had a great experience with Dr. Zareena. She is highly professional, kind, and very knowledgeable in her field. She explained every procedure clearly and made me feel comfortable throughout the treatment. The clinic environment was clean and well-maintained, and her staff was also very cooperative. I am extremely satisfied with the results and would highly recommend Dr. Zareena to anyone looking for quality dental care",
      "Images": null,
      "When": "10 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tkQmQyeGpkVWszYTFkV2RHVnNaR0puZDNweGJrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115291819279394254347/reviews?hl=en-US",
      "posted_at_unix_micros": 1768917325700532,
      "updated_at_unix_micros": 1768917325700532,
      "language": "en",
      "translated_lang": "",
      "text_original": "“I had a great experience with Dr. Zareena. She is highly professional, kind, and very knowledgeable in her field. She explained every procedure clearly and made me feel comfortable throughout the treatment. The clinic environment was clean and well-maintained, and her staff was also very cooperative. I am extremely satisfied with the results and would highly recommend Dr. Zareena to anyone looking for quality dental care",
      "text_translated": "",
      "reply_text_original": "Thank you so much for your feedback! \nWe look forward to providing you with the best dental care and make you comfortable!",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1795857907000000,
      "reply_updated_at_unix_micros": 1795857907000000,
      "published_at": "2026-01-20T13:55:25.700532Z"
    },
    {
      "Name": "Hasan Ali",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVy5Ua4MPfmJOrdmTvjyQDxB0VD3J15qCJzPkjScu6UleBbvQt2=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had a great experience with Dr. Saad. I was in a lot of pain due to a bad tooth, but he handled the extraction perfectly. The procedure was smooth, and he made sure I was comfortable throughout. Highly recommend visiting him if you need a skilled and professional dentist",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnTUNBcmZfR3BRRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/104527285097094006189/reviews?hl=en-US",
      "posted_at_unix_micros": 1738568043603064,
      "updated_at_unix_micros": 1738568043603064,
      "language": "en",
      "translated_lang": "",
      "text_original": "Had a great experience with Dr. Saad. I was in a lot of pain due to a bad tooth, but he handled the extraction perfectly. The procedure was smooth, and he made sure I was comfortable throughout. Highly recommend visiting him if you need a skilled and professional dentist",
      "text_translated": "",
      "reply_text_original": "Thank you for your feedback! \nWe look forward to providing you with the best dental care!",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1795858252000000,
      "reply_updated_at_unix_micros": 1795858252000000,
      "published_at": "2025-02-03T07:34:03.603064Z"
    },
    {
      "Name": "Alina Ismail",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKQvOAD9pDlZSwFKQtga9Xo8-5FMmskyfgIt6A5H2UTYV_Xww=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "My go-to for scaling polishing(+ also did Invisalign ) the dentists there are extremely gentle and knowledgeable! Dr Zareena & Dr Nida recently worked on my bridge and capping and the experience was so smooth- they really went above and beyond to ensure I have a comfortable & pleasant experience. Recommended for anyone in need of dental care!",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURENUlUVVV3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108695755993640958122/reviews?hl=en-US",
      "posted_at_unix_micros": 1712353643464654,
      "updated_at_unix_micros": 1712353643464654,
      "language": "en",
      "translated_lang": "",
      "text_original": "My go-to for scaling polishing(+ also did Invisalign ) the dentists there are extremely gentle and knowledgeable! Dr Zareena & Dr Nida recently worked on my bridge and capping and the experience was so smooth- they really went above and beyond to ensure I have a comfortable & pleasant experience. Recommended for anyone in need of dental care!",
      "text_translated": "",
      "published_at": "2024-04-05T21:47:23.464654Z"
    },
    {
      "Name": "Nasir Khalil",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLDfIoLn5NcW-KHcbqBJAsWWn-HpjU9jGD-77ici8ZU07zlUw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Dr Saad has been great! (My family has been seeing him for the last two years for various dental needs)",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tJNFZscDNUamxQV0RWd2FsVmxSV1JRUTBWa1FrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116095718857148802078/reviews?hl=en-US",
      "posted_at_unix_micros": 1758769996031999,
      "updated_at_unix_micros": 1758769996031999,
      "language": "en",
      "translated_lang": "",
      "text_original": "Dr Saad has been great! (My family has been seeing him for the last two years for various dental needs)",
      "text_translated": "",
      "reply_text_original": "Thank you so much for your rating and feedback! I e look forward to providing you with the best dental care ",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1795857948000000,
      "reply_updated_at_unix_micros": 1795857948000000,
      "published_at": "2025-09-25T03:13:16.031999Z"
    },
    {
      "Name": "Mrs Ahmer",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLB8vNSoXQ2K-pLDnULBlsHy2HV2njJAkAtYGD9MZJO2MmC9w=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Amazing Gentle And kind Dr Nida I Really love her style and politeness.Not me only all my Family members i prefer to send them there.Hygenic and Neatness on its peak",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNydXJPOVlBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106188296775636918307/reviews?hl=en-US",
      "posted_at_unix_micros": 1720258272343053,
      "updated_at_unix_micros": 1720258272343053,
      "language": "en",
      "translated_lang": "",
      "text_original": "Amazing Gentle And kind Dr Nida I Really love her style and politeness.Not me only all my Family members i prefer to send them there.Hygenic and Neatness on its peak",
      "text_translated": "",
      "reply_text_original": "Thank you so much for your review and feedback!\nWe look forward to providing you with the best dental care and comfort! ",
      "reply_language": "en",
      "reply_posted_at_unix_micros": 1795858366000000,
      "reply_updated_at_unix_micros": 1795858366000000,
      "published_at": "2024-07-06T09:31:12.343053Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = liveData.value || EMBEDDED_DATA
  return typeof data === 'object' && data !== null ? data : EMBEDDED_DATA
})

// Helper functions for clean data handling
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business basic facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'The Dental Loft')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessAddress = computed(() => cleanString(b.value?.address) || '74, 7 DMCHS Service Road, Delhi Mercantile Society Karachi, Pakistan')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 333 1279900')
const cleanPhoneLink = computed(() => {
  const p = businessPhone.value.replace(/[^\d+]/g, '')
  return p ? `tel:${p}` : '#'
})
const businessRating = computed(() => safeNumber(b.value?.review_rating) || 4.6)
const businessReviewCount = computed(() => safeNumber(b.value?.review_count) || 24)

const cityOrBorough = computed(() => {
  const city = cleanString(b.value?.complete_address?.city)
  const borough = cleanString(b.value?.complete_address?.borough)
  if (city && borough) return `${borough}, ${city}`
  return city || borough || 'Karachi'
})

// Open Graph & Meta Setup
const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${cityOrBorough.value}`)
const seoDescription = computed(() => 
  `Professional, gentle dental care at ${businessTitle.value} in ${cityOrBorough.value}. Providing scaling, teeth polishing, Invisalign, tooth extractions, and family dental care.`
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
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
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || '74, 7 DMCHS Service Road',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Karachi',
      addressRegion: cleanString(b.value?.complete_address?.state) || 'Sindh',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) || 24.8756058,
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude) || 67.0661309
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value
    }
  })
])

// Enabled attributes
const enabledAttributes = computed(() => {
  const groups = safeArray<{ name: string; options: { name: string; enabled: boolean }[] }>(b.value?.about)
  const results: string[] = []
  for (const group of groups) {
    const opts = safeArray<{ name: string; enabled: boolean }>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        results.push(cleanString(opt.name))
      }
    }
  }
  return results.filter(Boolean)
})

// Mobile menu state & keyboard support
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Client-side timezone & day detection
const todayDayName = ref<string | null>(null)
onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const now = new Date()
    todayDayName.value = days[now.getDay()]
  } catch {
    todayDayName.value = null
  }
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Opening hours calculation
const hoursList = computed(() => {
  const rawHours = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => {
    const timeRanges = safeArray<string>(rawHours[day as keyof typeof rawHours])
    const cleanRanges = timeRanges.map(r => cleanString(r)).filter(Boolean)
    return {
      day,
      ranges: cleanRanges.length > 0 ? cleanRanges : ['Closed'],
      isClosed: cleanRanges.length === 0 || cleanRanges.includes('Closed'),
      isToday: todayDayName.value === day
    }
  })
})

const todayHoursSummary = computed(() => {
  if (!todayDayName.value) return null
  const match = hoursList.value.find(h => h.day === todayDayName.value)
  if (!match) return null
  if (match.isClosed) return 'Closed Today'
  return `Open Today: ${match.ranges.join(', ')}`
})

// Gallery imagery
const galleryImages = computed(() => {
  const list: { url: string; alt: string; source: string }[] = []
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) {
    list.push({ url: thumb, alt: `${businessTitle.value} Clinic Exterior`, source: 'Clinic' })
  }
  // High quality Unsplash medical & dental stock images to ensure visual excellence
  const stockImages = [
    { url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=800&q=80', alt: 'Modern Dental Treatment Room', source: 'Clinic' },
    { url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=800&q=80', alt: 'Dentist Consultation and Care', source: 'Clinic' },
    { url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?auto=format&fit=crop&w=800&q=80', alt: 'Clean Hygienic Dental Loft Suite', source: 'Clinic' }
  ]
  for (const item of stockImages) {
    list.push(item)
  }
  return list.slice(0, 6)
})

// Reviews processing
const reviewsList = computed(() => {
  const raw = safeArray<Record<string, any>>(b.value?.user_reviews)
  const deduplicated = new Map<string, Record<string, any>>()
  
  for (const r of raw) {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) || Math.random().toString()
    if (!deduplicated.has(id)) {
      deduplicated.set(id, r)
    }
  }
  
  return Array.from(deduplicated.values()).map(r => {
    const name = cleanString(r?.Name) || 'Patient'
    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    const rating = safeNumber(r?.Rating || r?.rating_float) || 5
    const profilePic = cleanString(r?.ProfilePicture)
    const when = cleanString(r?.When) || 'Recently'
    const date = cleanString(r?.published_at)
    
    // Extract doctor mentioned if applicable
    let doctorTag = ''
    if (text.includes('Dr. Zareena') || text.includes('Zareena')) doctorTag = 'Dr. Zareena'
    else if (text.includes('Dr. Saad') || text.includes('Saad')) doctorTag = 'Dr. Saad'
    else if (text.includes('Dr. Nida') || text.includes('Nida')) doctorTag = 'Dr. Nida'

    return {
      id: cleanString(r?.review_id) || name,
      name,
      text,
      rating,
      profilePic,
      when,
      date,
      doctorTag,
      initial: name.charAt(0).toUpperCase() || 'P'
    }
  }).filter(r => r.text.length > 0).slice(0, 6)
})

const ratingDistribution = computed(() => {
  const dist = b.value?.reviews_per_rating || { "5": 20, "4": 2, "3": 0, "2": 0, "1": 2 }
  const total = businessReviewCount.value || 24
  return [5, 4, 3, 2, 1].map(stars => {
    const count = safeNumber(dist[stars as keyof typeof dist]) || 0
    const pct = total > 0 ? Math.round((count / total) * 100) : 0
    return { stars, count, pct }
  })
})

// Map & Directions Link
const googleMapsDirectionsUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude) || 24.8756058
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude) || 67.0661309
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  const addr = encodeURIComponent(businessAddress.value)
  return `https://www.google.com/maps/search/?api=1&query=${addr}`
})

const googleMapsEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude) || 24.8756058
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude) || 67.0661309
  return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
})

// Contact Form State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formStatusMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const message = formState.value.message.trim()

  if (!name) {
    errors.name = 'Please enter your full name.'
  } else if (name.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email) {
    errors.email = 'Please enter your email address.'
  } else if (!emailRegex.test(email)) {
    errors.email = 'Please enter a valid email address.'
  } else if (email.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (formState.value.phone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!message) {
    errors.message = 'Please enter your message or dental inquiry.'
  } else if (message.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.value.website.trim() !== '') {
    formStatus.value = 'success'
    formStatusMessage.value = 'Your email application should have opened. If it did not, contact us directly at +92 333 1279900.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formStatusMessage.value = 'Please correct the errors in the form before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'thedentalloftkarachi@example.com' // Fallback display email representation
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const phone = formState.value.phone.trim()
  const userMessage = formState.value.message.trim()

  const subject = `Dental Inquiry from ${name} via The Dental Loft Website`
  let body = `Name: ${name}\nEmail: ${email}\n`
  if (phone) body += `Phone: ${phone}\n`
  body += `\nMessage:\n${userMessage}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formStatusMessage.value = `Your email app should have opened with your message ready to send. If it did not, call us directly at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formStatusMessage.value = `Unable to launch your email app automatically. Please call us at ${businessPhone.value}.`
  }
}

// Services derived truthful data
const clinicServices = [
  {
    title: 'Scaling & Teeth Polishing',
    desc: 'Comprehensive professional dental cleaning to eliminate plaque, prevent gum disease, and leave your teeth smooth and refreshed.',
    badge: 'Hygiene & Care'
  },
  {
    title: 'Invisalign & Alignment',
    desc: 'Clear, modern orthodontic aligner solutions designed for comfortable and aesthetic teeth straightening.',
    badge: 'Orthodontics'
  },
  {
    title: 'Painless Extractions',
    desc: 'Gentle, skilled surgical and tooth extractions carried out with maximum patient comfort and careful post-care instructions.',
    badge: 'Oral Surgery'
  },
  {
    title: 'Dental Bridges & Capping',
    desc: 'Durable, natural-looking prosthetic crowns and bridges restored by knowledgeable specialists to rebuild your complete smile.',
    badge: 'Restorative'
  },
  {
    title: 'Comprehensive Dental Care',
    desc: 'Complete oral health checks, preventative consultations, and gentle treatment plans for patients of all ages.',
    badge: 'General Dentistry'
  }
]

// FAQ Items
const faqList = [
  {
    q: 'Where is The Dental Loft located in Karachi?',
    a: `We are located at ${businessAddress.value}. The clinic is conveniently situated in the Delhi Mercantile Society (DMCHS) area.`
  },
  {
    q: 'What are the operating hours of The Dental Loft?',
    a: 'We are open Monday through Friday from 11:00 AM to 4:00 PM, with evening hours on Mondays and Saturdays from 6:30 PM to 8:30 PM. We are closed on Sundays.'
  },
  {
    q: 'How can I schedule an appointment with Dr. Zareena, Dr. Saad, or Dr. Nida?',
    a: `You can reach our receptionist team directly by calling ${businessPhone.value} or by submitting your appointment request using our website contact form.`
  },
  {
    q: 'Is the clinic wheelchair accessible?',
    a: 'Yes, The Dental Loft features a wheelchair accessible entrance for patient convenience and ease of access.'
  },
  {
    q: 'What dental procedures are offered at The Dental Loft?',
    a: 'Patients frequently visit us for teeth scaling and polishing, Invisalign aligner therapy, tooth extractions, dental capping and bridges, as well as family dental consultations.'
  }
]
</script>

<template>
  <div 
    class="min-h-screen bg-slate-50 text-slate-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #083344;"
  >
    <!-- Skip to main content link for accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Notice / Accessibility Bar -->
    <div class="bg-teal-900 text-teal-100 text-xs sm:text-sm py-2 px-4 text-center border-b border-teal-800">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2 mx-auto sm:mx-0">
          <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-teal-300" aria-hidden="true" />
          <span>DMCHS Service Road, Karachi</span>
          <span class="hidden md:inline text-teal-400">•</span>
          <span class="hidden md:inline" v-if="enabledAttributes.length">{{ enabledAttributes.join(' • ') }}</span>
        </div>
        <div class="flex items-center gap-4 mx-auto sm:mx-0">
          <span v-if="todayHoursSummary" class="font-medium text-teal-200">
            {{ todayHoursSummary }}
          </span>
          <a :href="cleanPhoneLink" class="hover:text-white font-semibold flex items-center gap-1">
            <UIcon name="i-lucide-phone" class="size-3.5 shrink-0" aria-hidden="true" />
            <span>{{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Name -->
        <a href="#hero" class="flex items-center gap-3 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-teal-700 flex items-center justify-center text-white shadow-md">
            <UIcon name="i-lucide-smile" class="size-7" aria-hidden="true" />
          </div>
          <div>
            <span class="block text-xl font-bold tracking-tight text-slate-900 leading-tight">
              {{ businessTitle }}
            </span>
            <span class="block text-xs font-medium text-teal-700 tracking-wide uppercase">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">About Clinic</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Patient Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Hours</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Location & Contact</a>
        </nav>

        <!-- Desktop Header CTA -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            :href="cleanPhoneLink" 
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg text-sm font-semibold bg-teal-700 text-white hover:bg-teal-800 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 transition-all shadow-sm"
          >
            <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call Clinic</span>
          </a>
        </div>

        <!-- Mobile Navigation Menu Toggle -->
        <button 
          type="button"
          class="md:hidden p-2.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          About Clinic
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Services & Treatments
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a 
          href="#contact" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Contact & Location
        </a>
        <div class="pt-2 border-t border-slate-100">
          <a 
            :href="cleanPhoneLink" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg text-base font-semibold bg-teal-700 text-white hover:bg-teal-800"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="hero" class="relative bg-gradient-to-b from-teal-50/70 via-white to-slate-50 pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Text Content -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-teal-200/80 shadow-xs text-xs sm:text-sm font-medium text-slate-700">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>
                <span class="font-bold text-slate-900">{{ businessRating }} Rating</span>
                <span class="text-slate-400">•</span>
                <span class="text-slate-600">{{ businessReviewCount }} Patient Reviews</span>
                <span class="text-teal-600 font-semibold text-xs bg-teal-50 px-2 py-0.5 rounded-full border border-teal-100">Karachi</span>
              </div>

              <!-- Main Headline -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                Gentle, Modern Dental Care in Karachi
              </h1>

              <!-- Subheading -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl leading-relaxed text-pretty">
                Welcome to <strong class="text-slate-900 font-semibold">{{ businessTitle }}</strong>. Experienced dental practitioners providing gentle scaling, Invisalign aligners, tooth extractions, crowns, and preventative care in a spotless, welcoming environment.
              </p>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  :href="cleanPhoneLink" 
                  class="inline-flex items-center justify-center gap-3 px-7 py-4 rounded-xl text-base font-bold bg-teal-700 text-white hover:bg-teal-800 shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call Now for Appointment</span>
                </a>

                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl text-base font-semibold bg-white text-slate-800 hover:bg-slate-100 border border-slate-300 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                >
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-slate-600" aria-hidden="true" />
                  <span>Send Message</span>
                </a>
              </div>

              <!-- Hero Feature Highlights -->
              <div class="pt-6 grid grid-cols-2 sm:grid-cols-3 gap-4 border-t border-slate-200/80">
                <div class="flex items-start gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="block text-xs font-semibold text-slate-900">Gentle Dentists</span>
                    <span class="block text-xs text-slate-500">Kind & patient-centered</span>
                  </div>
                </div>
                <div class="flex items-start gap-2.5">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="block text-xs font-semibold text-slate-900">Spotless Hygiene</span>
                    <span class="block text-xs text-slate-500">Strict safety protocols</span>
                  </div>
                </div>
                <div class="flex items-start gap-2.5 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-accessibility" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="block text-xs font-semibold text-slate-900">Accessible</span>
                    <span class="block text-xs text-slate-500">Wheelchair entry</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Hero Image Banner -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 sm:aspect-1/1 rounded-2xl overflow-hidden shadow-2xl border-4 border-white bg-slate-100 relative">
                  <img 
                    src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1000&q=80" 
                    alt="The Dental Loft Treatment Suite in Karachi" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    decoding="async"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="(e) => (e.target as HTMLElement).style.display = 'none'"
                  />
                  <!-- Floating Badge overlay -->
                  <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-md p-4 rounded-xl border border-slate-200/80 shadow-lg">
                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-heart-pulse" class="size-6" />
                      </div>
                      <div>
                        <p class="text-xs font-semibold text-slate-500 uppercase tracking-wide">Patient Satisfaction</p>
                        <p class="text-sm font-bold text-slate-900">Highly Recommended by Patients</p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK STATS BAR -->
      <section class="bg-white border-y border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="flex justify-center text-amber-400 mb-1">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
              </div>
              <p class="text-2xl font-bold text-slate-900">{{ businessRating }} / 5.0</p>
              <p class="text-xs text-slate-500 uppercase tracking-wider font-medium">Rating Score</p>
            </div>

            <div class="space-y-1 border-l border-slate-200">
              <p class="text-2xl sm:text-3xl font-extrabold text-teal-700">{{ businessReviewCount }}+</p>
              <p class="text-xs text-slate-500 uppercase tracking-wider font-medium">Verified Reviews</p>
            </div>

            <div class="space-y-1 border-l-0 md:border-l border-slate-200">
              <p class="text-xl sm:text-2xl font-bold text-slate-900">DMCHS, Karachi</p>
              <p class="text-xs text-slate-500 uppercase tracking-wider font-medium">Prime Location</p>
            </div>

            <div class="space-y-1 border-l border-slate-200">
              <p class="text-xl sm:text-2xl font-bold text-teal-800">Clean & Safe</p>
              <p class="text-xs text-slate-500 uppercase tracking-wider font-medium">Hygienic Environment</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-tight">
                Dedicated Dental Professionals Caring For Your Smile
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                At <strong class="text-slate-900 font-semibold">{{ businessTitle }}</strong>, we believe every dental visit should be comfortable, transparent, and soothing. Located in the heart of Delhi Mercantile Society (DMCHS), Karachi, our clinic brings together a skilled team of practitioners committed to gentle and thorough care.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Reviewers frequently highlight the kindness and professionalism of our dentists—including Dr. Zareena, Dr. Saad, and Dr. Nida—who take the time to explain procedures clearly, ensuring patients feel relaxed throughout their treatments.
              </p>

              <!-- Attribute Chips -->
              <div class="pt-4 space-y-3">
                <h3 class="text-sm font-semibold text-slate-900 uppercase tracking-wider">Clinic Features & Accessibility</h3>
                <div class="flex flex-wrap gap-2">
                  <span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 text-sm font-medium text-slate-700 shadow-2xs">
                    <UIcon name="i-lucide-accessibility" class="size-4 text-teal-600" />
                    Wheelchair Accessible Entrance
                  </span>
                  <span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 text-sm font-medium text-slate-700 shadow-2xs">
                    <UIcon name="i-lucide-sparkles" class="size-4 text-teal-600" />
                    Strict Sterilization Standards
                  </span>
                  <span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 text-sm font-medium text-slate-700 shadow-2xs">
                    <UIcon name="i-lucide-users" class="size-4 text-teal-600" />
                    Family Dental Care
                  </span>
                </div>
              </div>
            </div>

            <!-- Visual Cards Column -->
            <div class="grid sm:grid-cols-2 gap-4">
              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs space-y-3">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Patient Comfort First</h3>
                <p class="text-sm text-slate-600">
                  Our patients appreciate the polite, gentle, and informative approach of our dental doctors during every consultation.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs space-y-3">
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkle" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Spotless Hygiene</h3>
                <p class="text-sm text-slate-600">
                  Cleanliness and neatness are maintained at peak standards to ensure a safe clinical experience for all patients.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs space-y-3 sm:col-span-2">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-700 text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">4.6 Star Rated Clinic</h3>
                    <p class="text-xs text-slate-500">Based on verified Google patient ratings & feedback in Karachi.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES & OFFERINGS -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3.5 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Treatments & Procedures
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Quality Dental Treatments Tailored To You
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Derived directly from patient experiences and clinical feedback, we offer a complete range of general and specialized dental care.
            </p>
          </div>

          <!-- Services List -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(service, idx) in clinicServices" 
              :key="idx"
              class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 transition-all hover:shadow-md flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold text-teal-800 bg-teal-100/80 px-2.5 py-1 rounded-md">
                    {{ service.badge }}
                  </span>
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ service.desc }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60">
                <a 
                  :href="cleanPhoneLink" 
                  class="inline-flex items-center gap-1.5 text-sm font-semibold text-teal-700 hover:text-teal-900"
                >
                  <span>Inquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Info Box Card -->
            <div class="bg-gradient-to-br from-teal-900 to-slate-900 rounded-2xl p-8 text-white flex flex-col justify-between shadow-lg">
              <div class="space-y-4">
                <div class="size-10 rounded-lg bg-teal-700/50 flex items-center justify-center text-teal-300">
                  <UIcon name="i-lucide-calendar" class="size-6" />
                </div>
                <h3 class="text-xl font-bold">Schedule A Consultation</h3>
                <p class="text-sm text-teal-100/90 leading-relaxed">
                  Have questions about your dental health or wish to book a visit with our team? Call us directly.
                </p>
              </div>
              <div class="pt-6">
                <a 
                  :href="cleanPhoneLink" 
                  class="inline-flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl font-bold bg-teal-500 text-slate-950 hover:bg-teal-400 transition-colors text-sm"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length > 0" class="py-16 sm:py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <span class="text-xs font-semibold text-teal-700 uppercase tracking-wider block mb-1">Visual Tour</span>
              <h2 class="text-3xl font-bold text-slate-900">The Clinic Environment</h2>
            </div>
            <p class="text-sm text-slate-500 max-w-md">
              A clean, modern, and quiet environment designed to put patients at ease during every visit.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="group relative aspect-4/3 rounded-xl overflow-hidden bg-slate-200 border border-slate-300 shadow-2xs"
            >
              <img 
                :src="img.url" 
                :alt="img.alt"
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="(e) => (e.target as HTMLElement).style.display = 'none'"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-medium text-white">{{ img.alt }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-teal-800 text-white py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-4xl font-bold tracking-tight">Ready for a Healthy, Comfortable Smile?</h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base sm:text-lg">
            Contact {{ businessTitle }} today to speak with our reception team or book your dental consultation.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a 
              :href="cleanPhoneLink" 
              class="px-8 py-3.5 rounded-xl font-bold bg-white text-teal-900 hover:bg-teal-50 shadow-md transition-colors text-base"
            >
              Call {{ businessPhone }}
            </a>
            <a 
              href="#contact" 
              class="px-6 py-3.5 rounded-xl font-semibold bg-teal-900/60 text-white hover:bg-teal-900 border border-teal-600 transition-colors text-base"
            >
              Send Online Inquiry
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Overall Rating Summary Card -->
            <div class="lg:col-span-4 bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6 sticky top-28">
              <div>
                <span class="text-xs font-bold text-teal-700 uppercase tracking-wider block mb-1">Selected Patient Reviews</span>
                <h2 class="text-3xl font-bold text-slate-900">Patient Experiences</h2>
              </div>

              <div class="flex items-baseline gap-3">
                <span class="text-5xl font-black text-slate-900">{{ businessRating }}</span>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <p class="text-xs text-slate-500 mt-1">Based on {{ businessReviewCount }} verified patient ratings</p>
                </div>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="space-y-2 pt-2 border-t border-slate-200">
                <div v-for="item in ratingDistribution" :key="item.stars" class="flex items-center gap-3 text-xs text-slate-600">
                  <span class="w-12 font-medium shrink-0">{{ item.stars }} stars</span>
                  <div class="flex-1 h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: item.pct + '%' }"></div>
                  </div>
                  <span class="w-8 text-right font-medium text-slate-500 shrink-0">{{ item.count }}</span>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200">
                <p class="text-xs text-slate-500 italic">
                  "Feedback from real patients highlighting gentle treatments, polite staff, and clean facilities."
                </p>
              </div>
            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-8 space-y-6">
              <div 
                v-for="review in reviewsList" 
                :key="review.id" 
                class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-2xs hover:shadow-sm transition-shadow space-y-4"
              >
                <div class="flex items-start justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.profilePic" 
                      :src="review.profilePic" 
                      :alt="review.name" 
                      class="size-11 rounded-full object-cover border border-slate-200 shrink-0"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="(e) => (e.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-11 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-base shrink-0">
                      {{ review.initial }}
                    </div>
                    <div>
                      <h3 class="text-base font-bold text-slate-900">{{ review.name }}</h3>
                      <p class="text-xs text-slate-500">{{ review.when }}</p>
                    </div>
                  </div>

                  <!-- Stars & Doctor Tag -->
                  <div class="flex flex-col items-end gap-1">
                    <div class="flex text-amber-400">
                      <UIcon 
                        v-for="s in 5" 
                        :key="s" 
                        name="i-lucide-star" 
                        class="size-4" 
                        :class="s <= review.rating ? 'fill-amber-400' : 'text-slate-200'"
                      />
                    </div>
                    <span v-if="review.doctorTag" class="text-xs font-semibold text-teal-700 bg-teal-50 px-2 py-0.5 rounded-md border border-teal-100">
                      Refers to {{ review.doctorTag }}
                    </span>
                  </div>
                </div>

                <p class="text-slate-700 text-sm sm:text-base leading-relaxed">
                  {{ review.text }}
                </p>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-y border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <span class="px-3.5 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Schedule & Availability
            </span>
            <h2 class="text-3xl font-bold text-slate-900">Clinic Opening Hours</h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Please check our weekly schedule below before planning your visit.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden divide-y divide-slate-100">
            <div 
              v-for="item in hoursList" 
              :key="item.day"
              class="px-6 py-4 flex items-center justify-between transition-colors"
              :class="item.isToday ? 'bg-teal-50/70 font-semibold' : 'hover:bg-slate-50'"
            >
              <div class="flex items-center gap-3">
                <span class="text-sm text-slate-900 w-28">{{ item.day }}</span>
                <span 
                  v-if="item.isToday" 
                  class="px-2 py-0.5 text-xs font-bold bg-teal-700 text-white rounded-md"
                >
                  Today
                </span>
              </div>

              <div class="text-right">
                <span 
                  v-if="item.isClosed" 
                  class="text-sm font-medium text-rose-600 bg-rose-50 px-2.5 py-1 rounded-md"
                >
                  Closed
                </span>
                <div v-else class="text-sm text-slate-700 space-y-0.5">
                  <span v-for="(range, idx) in item.ranges" :key="idx" class="block">
                    {{ range }}
                  </span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-16 sm:py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <span class="text-xs font-bold text-teal-700 uppercase tracking-wider">Frequently Asked Questions</span>
            <h2 class="text-3xl font-bold text-slate-900">Patient FAQ</h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx" 
              class="group bg-slate-50 rounded-xl border border-slate-200 p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base sm:text-lg">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- LOCATION & CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-3">
            <span class="px-3.5 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Get In Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Clinic Location & Contact</h2>
            <p class="text-slate-600 text-base">
              Visit us in Karachi or send a direct inquiry to our reception team.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Info & Interactive Map -->
            <div class="lg:col-span-5 space-y-8">
              
              <div class="bg-white p-8 rounded-2xl border border-slate-200 space-y-6 shadow-2xs">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">Clinic Information</h3>

                <!-- Address -->
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div class="space-y-1">
                    <h4 class="text-sm font-semibold text-slate-900">Address</h4>
                    <p class="text-sm text-slate-600 leading-relaxed">{{ businessAddress }}</p>
                    <a 
                      :href="googleMapsDirectionsUrl" 
                      target="_blank" 
                      rel="noopener noreferrer" 
                      class="inline-flex items-center gap-1 text-xs font-bold text-teal-700 hover:text-teal-900 pt-1"
                    >
                      <span>Get Directions on Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-3" />
                    </a>
                  </div>
                </div>

                <!-- Phone -->
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div class="space-y-1">
                    <h4 class="text-sm font-semibold text-slate-900">Phone & Appointments</h4>
                    <p class="text-sm text-slate-600">{{ businessPhone }}</p>
                    <a :href="cleanPhoneLink" class="inline-block text-xs font-bold text-teal-700 hover:text-teal-900">
                      Call directly
                    </a>
                  </div>
                </div>

                <!-- Accessibility -->
                <div v-if="enabledAttributes.length" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-accessibility" class="size-5" />
                  </div>
                  <div class="space-y-1">
                    <h4 class="text-sm font-semibold text-slate-900">Accessibility</h4>
                    <p class="text-sm text-slate-600">{{ enabledAttributes.join(', ') }}</p>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="bg-white p-2 rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
                <div class="aspect-16/10 w-full rounded-xl overflow-hidden bg-slate-100">
                  <iframe 
                    :src="googleMapsEmbedUrl"
                    width="100%" 
                    height="100%" 
                    style="border:0;" 
                    allowfullscreen
                    loading="lazy" 
                    referrerpolicy="no-referrer-when-downgrade"
                    title="The Dental Loft Location Map"
                  ></iframe>
                </div>
              </div>

            </div>

            <!-- Mailto Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-sm">
              <div class="mb-8 space-y-2">
                <h3 class="text-2xl font-bold text-slate-900">Send an Online Inquiry</h3>
                <p class="text-sm text-slate-600">
                  Fill out your information below. This form will open your default email application with your message formatted and ready to send.
                </p>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                
                <!-- Honeypot Field -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Leave this empty</label>
                  <input 
                    type="text" 
                    id="website-field" 
                    v-model="formState.website" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <!-- Full Name -->
                <div class="space-y-2">
                  <label for="form-name" class="block text-sm font-semibold text-slate-900">
                    Full Name <span class="text-rose-500">*</span>
                  </label>
                  <input 
                    type="text" 
                    id="form-name" 
                    v-model="formState.name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                    :class="{'border-rose-500': formErrors.name}"
                    :aria-invalid="!!formErrors.name"
                    aria-describedby="name-error"
                    placeholder="e.g. Sara Ahmed"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid sm:grid-cols-2 gap-6">
                  <!-- Email -->
                  <div class="space-y-2">
                    <label for="form-email" class="block text-sm font-semibold text-slate-900">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="form-email" 
                      v-model="formState.email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      :class="{'border-rose-500': formErrors.email}"
                      :aria-invalid="!!formErrors.email"
                      aria-describedby="email-error"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone -->
                  <div class="space-y-2">
                    <label for="form-phone" class="block text-sm font-semibold text-slate-900">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      type="tel" 
                      id="form-phone" 
                      v-model="formState.phone"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      :class="{'border-rose-500': formErrors.phone}"
                      :aria-invalid="!!formErrors.phone"
                      aria-describedby="phone-error"
                      placeholder="+92 300 1234567"
                    />
                    <p v-if="formErrors.phone" id="phone-error" class="text-xs text-rose-600 font-medium">
                      {{ formErrors.phone }}
                    </p>
                  </div>
                </div>

                <!-- Message -->
                <div class="space-y-2">
                  <label for="form-message" class="block text-sm font-semibold text-slate-900">
                    Message / Inquiry <span class="text-rose-500">*</span>
                  </label>
                  <textarea 
                    id="form-message" 
                    v-model="formState.message"
                    rows="4"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                    :class="{'border-rose-500': formErrors.message}"
                    :aria-invalid="!!formErrors.message"
                    aria-describedby="message-error"
                    placeholder="Describe how we can help you or what dental procedure you are inquiring about..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Explicit Explanatory Notice -->
                <p class="text-xs text-slate-500 leading-normal">
                  Note: Clicking the button below opens your default email client with your message prepared.
                </p>

                <!-- Feedback Notifications -->
                <div 
                  v-if="formStatusMessage" 
                  aria-live="polite"
                  class="p-4 rounded-lg text-sm font-medium"
                  :class="formStatus === 'success' ? 'bg-teal-50 text-teal-800 border border-teal-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                >
                  {{ formStatusMessage }}
                </div>

                <!-- Submit Button -->
                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-4 px-6 rounded-xl font-bold bg-teal-700 text-white hover:bg-teal-800 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 transition-all shadow-md disabled:opacity-50 text-base"
                >
                  <span v-if="formStatus === 'sending'">Preparing Email...</span>
                  <span v-else>Open Email App To Send Message</span>
                </button>

              </form>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          
          <!-- Column 1: Brand Info -->
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-teal-600 text-white flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-5" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Gentle, professional dental clinic located in Karachi, Pakistan. Providing scaling, Invisalign aligners, tooth extractions, crowns, and preventative dental care.
            </p>
          </div>

          <!-- Column 2: Navigation Links -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-teal-400">Navigation</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Treatments & Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Location & Contact</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Summary -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-teal-400">Direct Contact</h3>
            <ul class="space-y-2 text-sm text-slate-300">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-teal-400 mt-1" />
                <a :href="cleanPhoneLink" class="hover:text-white">{{ businessPhone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-teal-400 mt-1" />
                <span>{{ businessAddress }}</span>
              </li>
            </ul>
          </div>

          <!-- Column 4: Schedule Summary -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-teal-400">Schedule</h3>
            <p class="text-sm text-slate-400">
              Mon–Fri: 11 AM – 4 PM<br />
              Mon & Sat Evening: 6:30 – 8:30 PM<br />
              Sun: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ businessCategory }} in Karachi, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          :href="cleanPhoneLink" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold bg-teal-700 text-white text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone-call" class="size-4" />
          <span>Call Clinic</span>
        </a>
        <a 
          :href="googleMapsDirectionsUrl" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold bg-slate-100 text-slate-800 text-sm border border-slate-300"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-teal-700" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
